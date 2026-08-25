# RFC — Sistema de Webhooks de Notificação de Pedidos

## Metadados

- **Autor:** Diego (Engenheiro Sênior de Plataforma) / Larissa (Tech Lead)
- **Status:** Proposto para Revisão (Under Review)
- **Data:** 2026-05-21
- **Revisores:**
  - Larissa (Tech Lead)
  - Marcos (Product Manager)
  - Bruno (Engenheiro Pleno, Time de Pedidos)
  - Sofia (Engenheira de Segurança)
- **Decisões Relacionadas (ADRs):**
  - [ADR-001: Padrão Transactional Outbox no MySQL](adrs/ADR-001-padrao-transactional-outbox-no-mysql.md)
  - [ADR-002: Worker em Processo Desacoplado com Polling](adrs/ADR-002-worker-desacoplado-com-polling.md)
  - [ADR-003: Política de Retry com Backoff Exponencial e DLQ](adrs/ADR-003-politica-de-retry-com-backoff-exponencial-e-dlq.md)
  - [ADR-004: Autenticação HMAC-SHA256 com Segredo Rotacionável por Endpoint](adrs/ADR-004-autenticacao-hmac-sha256-com-segredo-rotacionavel-por-endpoint.md)
  - [ADR-005: Garantia de Entrega At-Least-Once com Deduplicação via Event ID](adrs/ADR-005-garantia-de-entrega-at-least-once-com-deduplicacao-via-event-id.md)
  - [ADR-006: Reuso de Padrões Arquiteturais, Middlewares e Erros da Codebase](adrs/ADR-006-reuso-de-padroes-arquiteturais-middlewares-e-erros-da-codebase.md)
  - [ADR-007: Snapshot de Payload Imutável na Persistência do Evento](adrs/ADR-007-snapshot-de-payload-imutavel-na-persistencia-do-evento.md)

---

## 1. Resumo Executivo (TL;DR)

Propomos a implementação de um subsistema outbound de webhooks assíncrono para notificar clientes B2B em tempo real (< 10s) sobre mudanças de status em pedidos. 

A arquitetura adota o padrão **Transactional Outbox** persistido no próprio banco de dados MySQL existente dentro da transação de transição de status (`prisma.$transaction`), desacoplando o fluxo crítico de pedidos das chamadas HTTP externas. Um processo **Worker** independente executará polling a cada 2 segundos, despachando notificações assinadas com **HMAC-SHA256** (segredo único por endpoint com suporte a rotação suave em 24h), política de retentativa em **5 etapas com backoff exponencial** (~15h de cobertura) e persistência em **Dead Letter Queue (DLQ)** com endpoint administrativo para replay manual.

Toda a solução reutiliza integralmente a infraestrutura e padrões vigentes da codebase Node.js/TypeScript (Prisma, Zod, AppError, Pino Logger, autenticação JWT e middlewares).

---

## 2. Contexto e Problema

Clientes corporativos B2B estratégicos (Atlas Comercial, MaxDistribuição e Nova Cargo) necessitam sincronizar seus sistemas legados/ERPs assim que os pedidos mudam de status no OMS (ex: `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`).

Atualmente, sem um mecanismo de push/notificação, esses clientes realizam *polling* frequente no endpoint `GET /api/v1/orders`. Esse padrão acarreta:
1. **Ineficiência e custo:** Alto consumo de I/O e conexões no OMS para consultas que frequentemente não retornam mudanças.
2. **Latência de integração:** Atraso na sincronização do cliente proporcional ao intervalo de consulta.
3. **Risco de Churn Comercial:** Clientes manifestaram insatisfação formal com risco de migração para concorrentes caso a capacidade de notificação em tempo real não seja entregue até o fim do trimestre corrente.

---

## 3. Proposta Técnica

A solução é composta por 4 pilares arquiteturais fundamentais:

```
[ Cliente API ]
       │  (PATCH /orders/:id/status)
       ▼
┌─────────────────────────────────────────────────────────────┐
│ OMS API (src/server.ts)                                     │
│  └─ OrderService.changeStatus                               │
│       │                                                     │
│       ▼  prisma.$transaction (ACID)                         │
│       ├─ 1. UPDATE orders SET status = :to                  │
│       ├─ 2. INSERT INTO order_status_history                │
│       ├─ 3. UPDATE products (stock debit/replenish)         │
│       └─ 4. INSERT INTO webhook_outbox (Snapshot JSON)      │
└─────────────────────────────────────────────────────────────┘
                               │
                      [ MySQL Database ]
                               │
┌──────────────────────────────┴──────────────────────────────┐
│ Webhook Worker (src/worker.ts)                              │
│  └─ Polling Loop (a cada 2s)                                │
│       ├─ 1. SELECT * FROM webhook_outbox WHERE status='PEND'│
│       ├─ 2. Computar HMAC-SHA256(payload, secret)           │
│       ├─ 3. POST https://client.b2b/webhook (Timeout 10s)   │
│       ├─ 4a. [Sucesso 2xx] -> INSERT delivery + mark DELIV  │
│       ├─ 4b. [Falha <5 retries] -> UPDATE nextRetryAt       │
│       └─ 4c. [Falha >=5] -> INSERT INTO webhook_dead_letter │
└─────────────────────────────────────────────────────────────┘
```

### 3.1. Publicação Atômica (Transactional Outbox)
No momento da transição de status (`OrderService.changeStatus`), caso o cliente possua webhooks ativos configurados para ouvir o novo status, um registro contendo o snapshot JSON imutável do evento é gravado na tabela `webhook_outbox` dentro da mesma transação de banco de dados.

### 3.2. Processo de Envio Desacoplado (Worker)
Um processo Node.js dedicado (`src/worker.ts`) roda continuamente em loop assíncrono a cada 2 segundos, consumindo lotes de eventos pendentes. Essa separação garante que a API Express não sofra interferência nem bloqueios de I/O de rede externa.

### 3.3. Segurança e Integridade Criptográfica
As requisições enviadas pelo worker exigem obrigatoriamente protocolo HTTPS e carregam o cabeçalho `X-Signature` contendo o hash HMAC-SHA256 calculado sobre o payload usando a chave secreta gerada por endpoint. Chaves podem ser rotacionadas a qualquer momento mantendo a chave antiga válida por 24 horas (grace period).

### 3.4. Resiliência e Recuperação de Falhas
Falhas de envio (erros de rede, timeouts de 10s ou respostas HTTP fora da faixa 2xx) acionam retentativas com backoff exponencial escalonado (1m, 5m, 30m, 2h, 12h). Após a 5ª falha consecutiva, o evento é isolado na tabela `webhook_dead_letter` (DLQ), ficando disponível para replay manual por usuários com papel `ADMIN`.

---

## 4. Alternativas Consideradas e Descartadas

A tabela a seguir consolida as alternativas técnicas avaliadas pela equipe durante a concepção da arquitetura:

| Alternativa | Descrição | Motivo do Descarte / Trade-off |
|---|---|---|
| **1. Disparo HTTP Síncrono no OrderService** | Executar o POST HTTP diretamente dentro do fluxo de `changeStatus` | **Descartada:** Quebra a resiliência do sistema. Uma lentidão ou queda no cliente travaria a transação do banco ou causaria rollback indevido na mudança de status do pedido. Viola o princípio de desacoplamento. |
| **2. Fila / Mensageria Externa (Redis Streams / RabbitMQ / Kafka)** | Utilizar um broker externo para enfileirar as notificações | **Descartada:** Complexidade de infraestrutura e custo operacional desnecessários para a escala atual da equipe. Além disso, introduziria o problema de dual-write (inconsistência entre commit no MySQL e publicação no broker). |
| **3. Triggers no MySQL com Notificação Externa** | Criar triggers no banco para alertar o worker | **Descartada:** O MySQL não possui suporte a pub/sub nativo para consumidores externos (semelhante ao LISTEN/NOTIFY do PostgreSQL). Dependeria de hacks instáveis de sistema operacional. |
| **4. Retentativas Imediatas e Agressivas (3x em 30 min)** | Política de retry curta | **Descartada:** Clientes B2B possuem rotinas de manutenção programada que frequentemente duram mais de 2 horas. Uma janela de 30 minutos descartaria eventos legítimos prematuramente. |
| **5. Garantia Estrita de Exactly-Once Delivery** | Tentar assegurar que o cliente nunca receba eventos duplicados | **Descartada:** Inviável tecnicamente sobre HTTP sem protocolos pesados de consenso distribuído (2PC). Adotou-se At-Least-Once com cabeçalho de deduplicação `X-Event-Id` no cliente. |

---

## 5. Questões em Aberto e Escopo Futuro

Os seguintes pontos foram levantados durante o alinhamento técnico e classificados como adiados ou para observação operacional:

1. **Rate Limiting de Saída por Cliente (Outbound Throttling):**
   - *Ponto:* Se um cliente B2B processar centenas de pedidos simultaneamente (ex: importação em lote), o worker disparará centenas de requisições concorrentes contra o mesmo servidor receptor, podendo sobrecarregá-lo.
   - *Status:* **Em Aberto / Monitorar em Produção**. Decidiu-se observar o comportamento em homologação/produção e implementar controle de concorrência por domínio de cliente se virar gargalo real.
2. **Notificação por E-mail em Casos de Falha Recorrente:**
   - *Ponto:* Enviar e-mail de alerta para o contato técnico do cliente após 3 falhas seguidas no endpoint.
   - *Status:* **Fora de Escopo da Fase 1**. Requer integração com provedor de e-mail transacional (SendGrid/SES). Adiado para a Fase 2.
3. **Dashboard Visual no Painel Web:**
   - *Ponto:* Interface gráfica para clientes cadastrarem webhooks e consultarem logs de entrega.
   - *Status:* **Fora de Escopo do Backend**. O backend fornecerá 100% das APIs REST necessárias para que o time de frontend construa o portal em projeto separado.
4. **Escalabilidade Horizontal de Workers (Multi-worker):**
   - *Ponto:* Caso o volume de outbox cresça substancialmente, como múltiplos processos workers consumirão a tabela sem colisão de eventos?
   - *Status:* **Planejado para Fase Futura**. A fase inicial operará com single-worker garantindo ordenação natural por `createdAt`. Caso necessário, adotaremos particionamento por `customerId` ou locks com `SELECT ... FOR UPDATE SKIP LOCKED`.

---

## 6. Impacto e Riscos

| Risco | Impacto | Estratégia de Mitigação |
|---|---|---|
| **Crescimento da tabela `webhook_outbox`** | Médio | Criação de índices otimizados (`status`, `createdAt`, `nextRetryAt`) e planejamento de rotina de arquivamento/expurgo para eventos com mais de 30 dias. |
| **Sobrecarga no MySQL por Polling Frequente** | Baixo | Intervalo de 2 segundos com queries filtradas por índice consome fração desprezível de CPU e I/O. Batch sizes controlados (ex: 50 a 100 registros por ciclo). |
| **Vazamento de Segredo HMAC** | Alto | Segredos exclusivos por endpoint (nunca globais) e endpoint de rotação rápida com grace period de 24 horas. |
| **Bloqueio do Worker por Endpoints Lentos** | Médio | Timeout estrito de 10 segundos em todas as requisições HTTP outbound via `AbortController` / `fetch`. |

---

## 7. Próximos Passos

1. Revisão e aprovação formal desta RFC pela equipe de engenharia e segurança.
2. Especificação técnica detalhada dos fluxos, esquemas de banco e contratos no **FDD (Feature Design Document)**.
3. Início dos ciclos de desenvolvimento (estimados em 3 sprints, incluindo janela de 2 dias úteis para auditoria de segurança da Sofia).

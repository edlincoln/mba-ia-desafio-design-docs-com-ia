# PRD — Product Requirements Document: Sistema de Webhooks de Notificação de Pedidos

## 1. Resumo e Contexto da Feature

O Order Management System (OMS) é a plataforma central de gerenciamento de pedidos da empresa, processando operações de venda, controle de estoque e transições de ciclo de vida de pedidos corporativos. Três clientes estratégicos B2B de alto volume — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — solicitaram formalmente a capacidade de receber notificações automáticas em tempo real ("push") sempre que o status de seus pedidos for alterado no OMS.

Atualmente, esses clientes realizam consultas periódicas repetitivas (*polling*) no endpoint `GET /api/v1/orders` para verificar se houve alteração de status. Esse modelo acarreta alto consumo desnecessário de infraestrutura para o OMS, gera atrasos na sincronização dos sistemas dos clientes e degrada a experiência de integração. A Atlas Comercial comunicou que a entrega desse recurso até o fim do trimestre corrente é condição mandatória para a renovação contratual, representando risco crítico de *churn* caso não seja atendida.

---

## 2. Problema e Motivação

### 2.1. Problemas Identificados
1. **Ineficiência de Rede e Servidor:** Milhares de requisições `GET /api/v1/orders` são disparadas diariamente por clientes sem que haja qualquer mudança de status, consumindo I/O de banco e conexões da API.
2. **Latência de Negócio no Cliente:** O cliente só descobre que um pedido foi pago (`PAID`), despachado (`SHIPPED`) ou entregue (`DELIVERED`) no próximo ciclo de consulta manual ou agendada, atrasando faturamento e logística.
3. **Risco Comercial Iminente:** Atrasos na entrega de integração em tempo real colocam em risco a retenção das contas corporativas Atlas Comercial, MaxDistribuição e Nova Cargo no final do trimestre.

### 2.2. Motivação da Solução
A implementação de uma arquitetura outbound de webhooks resolverá a deficiência de comunicação, invertendo o modelo de *pull* para *push*, eliminando o tráfego de polling inútil e garantindo a retenção dos clientes estratégicos.

---

## 3. Público-Alvo e Cenários de Uso

### 3.1. Personas e Públicos
- **Desenvolvedores e Engenheiros de Integração dos Clientes B2B:** Profissionais responsáveis por configurar endpoints HTTP receptores, validar assinaturas HMAC e integrar o ERP/WMS do cliente com o OMS.
- **Operadores de Sistema / Atendimento B2B:** Usuários internos que acompanham pedidos e auxiliam clientes com dúvidas sobre notificações de entrega.
- **Administrador da Plataforma (Role ADMIN):** Engenheiros de suporte e sustentação que auditam falhas de integração e realizam reprocessamento manual de eventos que esgotaram retentativas na Dead Letter Queue (DLQ).

### 3.2. Cenários de Uso Principais
- **Cenário 1 (Configuração Inicial):** O desenvolvedor da Atlas Comercial cadastra a URL do seu endpoint HTTPS via API, define que quer receber notificações dos status `PAID`, `SHIPPED` e `DELIVERED`, e recebe a chave secreta gerada para validação de assinatura.
- **Cenário 2 (Notificação em Tempo Real):** Um operador aprova o pagamento de um pedido (`PENDING` -> `PAID`). Em menos de 2 segundos, o servidor da Atlas recebe um `POST` HTTPS assinado contendo os dados da transição e atualiza seu ERP automaticamente.
- **Cenário 3 (Recuperação de Indisponibilidade do Cliente):** O servidor da MaxDistribuição passa por manutenção de 2 horas. O OMS retenta o envio automaticamente com intervalos progressivos (1m, 5m, 30m, 2h) e entrega a notificação com sucesso assim que o servidor do cliente retorna ao ar.
- **Cenário 4 (Auditoria e Replay de Falhas Críticas):** A Nova Cargo altera a URL do seu servidor sem atualizar no OMS, esgotando as 5 tentativas. O evento é movido para a DLQ. Após a Nova Cargo corrigir o endpoint, o administrador do OMS aciona o replay manual do evento pela API de administração.

---

## 4. Objetivos e Métricas de Sucesso

| Objetivo | Métrica Quantitativa | Meta Estabelecida | Fonte / Justificativa |
|---|---|---|---|
| **Velocidade de Notificação** | Latência de entrega (tempo entre commit do pedido e chegada no endpoint do cliente) | **< 10 segundos** no p99 (Média operacional de 2 a 3 segundos) | Definição formal com os clientes B2B na reunião ([09:02] Marcos) |
| **Redução de Carga Inútil** | Volume de requisições de polling `GET /api/v1/orders` com retorno vazio | **Redução de >= 80%** no tráfego de polling dos clientes integrados | PROPOSTA — NÃO DEFINIDA NA REUNIÃO (Meta de eficiência técnica) |
| **Taxa de Confiabilidade de Entrega** | Percentual de eventos gerados entregues com sucesso dentro da janela de retry | **>= 99.9%** de sucesso na entrega | PROPOSTA — NÃO DEFINIDA NA REUNIÃO (Meta de disponibilidade) |
| **Retenção de Clientes B2B** | Churn de clientes corporativos no final do trimestre | **0% de churn** (100% de retenção de Atlas, MaxDistribuição e Nova Cargo) | Requisito de negócio estratégico ([09:00] Marcos, [09:45] Marcos) |
| **Prazo de Entrega** | Tempo total de engenharia, testes e auditoria de segurança | **3 sprints** de desenvolvimento + 2 dias de auditoria de segurança | Estimativa técnica da Tech Lead e Segurança ([09:46] Larissa, [09:46] Sofia) |

---

## 5. Escopo do Produto

### 5.1. Escopo Incluso (In-Scope)
- CRUD completo de Webhook Endpoints por cliente autenticado via API REST.
- Suporte a filtros de eventos por status do pedido (`events: ["PAID", "SHIPPED", ...]`).
- Geração automática de segredo HMAC exclusivo por endpoint e rotação de segredo com grace period de 24 horas.
- Publicação atômica transacional de eventos no banco de dados MySQL (Transactional Outbox).
- Despacho assíncrono por processo worker independente com intervalo de polling de 2 segundos.
- Assinatura digital das requisições via HMAC-SHA256 e cabeçalhos de segurança (`X-Signature`, `X-Event-Id`, `X-Timestamp`, `X-Webhook-Id`).
- Política de resiliência com 5 retentativas em backoff exponencial (1m, 5m, 30m, 2h, 12h) cobrindo ~15 horas.
- Dead Letter Queue (DLQ) persistida em tabela dedicada e endpoint de replay manual restrito a usuários `ADMIN`.
- Consulta pública de histórico de entregas (`GET /webhooks/:id/deliveries`) com paginação e diagnóstico de falhas.

### 5.2. Fora de Escopo (Explicitamente Descartados ou Adiados)
1. **Notificação por E-mail em Falhas Recorrentes:** Descartado para a fase atual ([09:37] Larissa). Não haverá envio de e-mails para operadores do cliente em caso de falha de webhook; adiado para avaliação na Fase 2.
2. **Dashboard Visual / Painel Web:** Descartado para o time de backend ([09:40] Larissa). Toda a gestão é realizada estritamente via endpoints REST. A interface visual faz parte de projeto futuro do time de frontend.
3. **Webhooks Inbound (Recepção de terceiros):** Descartado ([09:02] Sofia, [09:02] Marcos). O sistema contempla apenas notificações outbound do OMS para os clientes.
4. **Rate Limiting Outbound Ativo de Saída:** Adiado ([09:39] Diego, [09:39] Larissa). O controle de vazão de requisições por domínio de cliente será observado em produção antes de qualquer implementação.
5. **Garantia Estrita de Exactly-Once:** Descartado ([09:25] Diego). O sistema adota a garantia At-Least-Once; cabe ao receptor deduplicar requisições utilizando o `X-Event-Id`.

---

## 6. Requisitos Funcionais

- **RF-01 (Cadastro de Webhook Endpoint):** O sistema deve permitir que clientes autenticados cadastrem um endpoint de webhook informando a URL (obrigatoriamente `https://`) e a lista de status de pedidos a serem monitorados. O sistema deve gerar e retornar um segredo HMAC único na criação.
- **RF-02 (Listagem de Endpoints):** O sistema deve permitir que o cliente consulte todos os endpoints de webhook cadastrados sob seu `customerId`, omitindo as chaves secretas por segurança.
- **RF-03 (Atualização de Configurações):** O sistema deve permitir que o cliente atualize a URL de destino, a lista de status monitorados ou ative/desative o endpoint via requisição `PATCH`.
- **RF-04 (Exclusão de Endpoint):** O sistema deve permitir a remoção física ou lógica de um endpoint de webhook via requisição `DELETE`.
- **RF-05 (Rotação Segura de Segredo Criptográfico):** O sistema deve permitir a solicitação de rotação da chave secreta HMAC (`POST /rotate-secret`). O sistema deve gerar um novo segredo e manter o segredo anterior válido para verificação por exatamente 24 horas (grace period).
- **RF-06 (Disparo Atômico de Notificação na Mudança de Status):** Sempre que o status de um pedido for alterado no método `OrderService.changeStatus`, o sistema deve persistir atomicamente na tabela `webhook_outbox` o evento de notificação para todos os endpoints ativos do cliente que estejam configurados para aquele status.
- **RF-07 (Filtragem de Eventos na Inserção):** O sistema deve filtrar os eventos no momento da inserção na outbox, gravando registros apenas para os endpoints que demonstraram interesse explícito no novo status do pedido, evitando consumo inútil de banco.
- **RF-08 (Assinatura HMAC-SHA256 e Headers de Segurança):** Para cada notificação enviada, o worker deve calcular o hash HMAC-SHA256 sobre o corpo da requisição e transmiti-lo no header `X-Signature`, juntamente com `X-Event-Id`, `X-Timestamp` e `X-Webhook-Id`.
- **RF-09 (Retentativa Automática com Backoff Exponencial):** Em caso de falha de conexão, timeout de 10s ou resposta com status HTTP diferente de 2xx, o sistema deve retentar o envio em até 5 vezes nos intervalos de 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas.
- **RF-10 (Isolamento em Dead Letter Queue):** Após o esgotamento da 5ª tentativa sem sucesso, o evento deve ser movido para a tabela `webhook_dead_letter` contendo o payload e o log da última falha.
- **RF-11 (Replay Manual de DLQ por Administrador):** O sistema deve fornecer endpoint protegido (`POST /admin/webhooks/dead-letter/:id/replay`), acessível exclusivamente por usuários com papel `ADMIN`, para reenfileirar manualmente eventos da DLQ na outbox.
- **RF-12 (Consulta de Histórico de Entregas):** O sistema deve permitir a consulta paginada do histórico de entregas de cada webhook (`GET /webhooks/:id/deliveries`), detalhando status (SUCCESS/FAILED), código HTTP retornado, tempo de resposta (`durationMs`) e motivo da falha.

---

## 7. Requisitos Não Funcionais

- **RNF-01 (Latência de Entrega):** O tempo total entre a transição de status no banco de dados e a emissão do request HTTP pelo worker não deve ultrapassar 10 segundos no pior caso (latência média entre 2 e 3 segundos).
- **RNF-02 (Confiabilidade e Atomicidade):** O registro do evento na outbox deve compartilhar a mesma transação SQL da mutação do pedido, garantindo 100% de consistência sem risco de escritas duplas (zero inconsistência transacional).
- **RNF-03 (Semântica At-Least-Once):** O sistema deve garantir a entrega de ao menos uma vez para todo evento emitido, fornecendo `event_id` único para que o cliente realize deduplicação idempotente.
- **RNF-04 (Segurança em Trânsito e Repouso):** Todas as URLs de webhook devem obrigatoriamente utilizar protocolo TLS (`https://`). Chaves secretas devem ser mascaradas em logs e manipuladas exclusivamente de forma segura.
- **RNF-05 (Isolamento de Processos):** O worker de background deve rodar em processo Node.js independente (`src/worker.ts`), impedindo que lentidões em clientes externos afetem o throughput ou causem bloqueio do event-loop da API Express.
- **RNF-06 (Limite de Tamanho de Payload):** O corpo do evento serializado não deve exceder 64 KB (65.536 bytes). Payloads maiores devem ser rejeitados com erro para prevenir abusos de memória e banda.
- **RNF-07 (Padronização e Reuso da Codebase):** O módulo deve seguir estritamente as convenções de código TypeScript vigentes, schemas Zod, classes de erro baseadas em `AppError` com prefixo `WEBHOOK_*`, e logging via Pino.

---

## 8. Decisões e Trade-offs Principais

As decisões fundamentais que orientam o produto estão formalizadas nos seguintes ADRs:
- **Transactional Outbox no MySQL ([ADR-001](adrs/ADR-001-padrao-transactional-outbox-no-mysql.md)):** Prioriza a integridade dos dados e o reuso da infraestrutura MySQL existente sobre a introdução de novos clusters de mensageria (como Redis/Kafka).
- **Worker Desacoplado com Polling de 2s ([ADR-002](adrs/ADR-002-worker-desacoplado-com-polling.md)):** Prioriza a estabilidade da API e a simplicidade operacional, aceitando uma latência fixa de 2s para atender o SLA de < 10s.
- **Backoff Exponencial de 5 Etapas e DLQ ([ADR-003](adrs/ADR-003-politica-de-retry-com-backoff-exponencial-e-dlq.md)):** Prioriza a cobertura de janelas longas de manutenção de clientes (~15h) e proteção contra sobrecarga.
- **HMAC-SHA256 com Secret por Endpoint e Rotação 24h ([ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-com-segredo-rotacionavel-por-endpoint.md)):** Prioriza o isolamento de credenciais e a disponibilidade durante rotações de chaves.
- **Entrega At-Least-Once com Deduplicação via Event-ID ([ADR-005](adrs/ADR-005-garantia-de-entrega-at-least-once-com-deduplicacao-via-event-id.md)):** Delega a responsabilidade de idempotência ao receptor para viabilizar alta resiliência sobre HTTP.
- **Snapshot Imutável na Inserção ([ADR-007](adrs/ADR-007-snapshot-de-payload-imutavel-na-persistencia-do-evento.md)):** Garante fidelidade histórica exata do momento da mudança de status, eliminando race conditions.

---

## 9. Dependências

- **Módulo de Pedidos (`src/modules/orders/`):** Ponto de origem dos eventos na transição `changeStatus`.
- **Módulo de Autenticação (`src/modules/auth/`):** Fornecimento de tokens JWT e controle de papéis (`ADMIN`, `OPERATOR`).
- **Banco de Dados MySQL & Prisma ORM:** Persistência transacional e modelagem relacional.
- **Rede Externa / Provedores de DNS:** Conectividade de saída HTTPS para os servidores dos clientes B2B.

---

## 10. Riscos e Matriz de Mitigação

| Risco Identificado | Probabilidade | Impacto | Estratégia de Mitigação |
|---|---|---|---|
| **Indisponibilidade Prolongada do Cliente B2B** | Média | Médio | Política de retentativa com 5 etapas de backoff exponencial (~15h de cobertura) e isolamento seguro na DLQ sem perda de dados. |
| **Vazamento ou Comprometimento de Chave Secreta** | Baixa | Alto | Chaves exclusivas por endpoint (segregação total entre clientes) e mecanismo de rotação imediata com suporte a 24h de grace period. |
| **Sobrecarga de Conexões Externas por Lentidão de Clientes** | Média | Alto | Timeout rígido de 10 segundos por requisição HTTP outbound e limitação da quantidade de eventos processados simultaneamente em cada lote de polling. |
| **Crescimento Desordenado da Tabela de Outbox** | Alta | Baixo | Índices eficientes em `(status, nextRetryAt)` e planejamento de rotina de arquivamento/expurgo de eventos entregues após 30 dias. |

---

## 11. Critérios de Aceitação de Produto

1. O cliente consegue cadastrar um endpoint de webhook HTTPS e receber seu segredo criptográfico exclusivo.
2. Ao realizar a mudança de status de um pedido via `PATCH /api/v1/orders/:id/status`, a notificação HTTP é entregue no endpoint cadastrado em menos de 10 segundos contendo assinatura válida `X-Signature` e cabeçalho `X-Event-Id`.
3. Notificações destinadas a clientes indisponíveis são retentadas conforme a tabela de backoff (1m, 5m, 30m, 2h, 12h) e direcionadas para a DLQ após a 5ª tentativa falha.
4. Administradores autenticados com papel `ADMIN` conseguem acionar o replay manual de eventos da DLQ com sucesso.
5. A rotação de chave secreta permite que o cliente continue validando assinaturas com o segredo antigo durante as 24 horas subsequentes à rotação.
6. A execução de toda a suíte de testes de regressão de pedidos e autenticação (`npm test`) passa sem nenhuma falha.

---

## 12. Estratégia de Testes e Validação

- **Testes de Integração de API:** Cobertura completa de todos os endpoints REST de webhooks com `supertest`, validando autenticação, validações Zod e formatos de resposta.
- **Testes de Worker e Resiliência:** Testes automatizados com mocks de servidores HTTP simulando respostas `200 OK`, `500 Error`, timeouts (> 10s) e validação de transição para DLQ.
- **Testes de Assinatura Criptográfica:** Validação de ponta a ponta da geração de HMAC-SHA256 e verificação de integridade no receptor de teste.
- **Auditoria de Segurança:** Alocação de 2 dias úteis de revisão técnica pela Engenheira de Segurança (Sofia) antes do deploy em produção.

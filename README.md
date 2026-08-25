# Documentação do Processo: Da Reunião ao Pacote de Design Docs com IA

## 1. Sobre o Desafio

Este projeto consiste na transformação sistemática da transcrição de uma reunião técnica de engenharia (`TRANSCRICAO.md`) e do código-fonte de um Order Management System (OMS) em Node.js/TypeScript em um **pacote completo, consistente e acionável de especificações técnicas (Design Docs)** seguindo a metodologia **Specification-Driven Development (SDD)**.

O objetivo do desafio é capacitar futuros agentes autônomos de IA e desenvolvedores a implementarem a feature de **Sistema de Webhooks de Notificação de Pedidos** de maneira determinística, segura e sem ambiguidades, sem que seja necessário reinterpretar a reunião original ou correr o risco de alucinações sobre requisitos, decisões ou caminhos do repositório.

---

## 2. Ferramentas de IA Utilizadas

Durante todo o processo de engenharia documental, foram empregadas ferramentas de Inteligência Artificial para análise semântica de transcrições, inspeção estática de código e geração/validação de especificações:

- **Antigravity AI Agent (Google DeepMind):** Agente de engenharia avançada utilizado como maestro principal para leitura da codebase, orquestração das fases de SDD, geração de artefatos Markdown, checagem de consistência cruzada e validação de caminhos no filesystem.
- **Modelos Fundamentais Gemini 3.7 Pro / Flash:** Modelos de raciocínio profundo aplicados para interpretação da transcrição com marcação de timestamps por participante, análise de trade-offs arquiteturais nos ADRs, detalhamento de contratos de dados em JSON Schema / Zod no FDD e estruturação da matriz de rastreabilidade.
- **Linters e Extensões Estáticas:** Validação read-only de arquivos e conformidade de sintaxe Markdown e esquemas de dados.

---

## 3. Workflow Adotado

O trabalho foi conduzido em uma pipeline sequencial rigorosa, garantindo que decisões fundamentais fossem consolidadas antes do detalhamento técnico e da visão de produto:

```
┌────────────────────────────────────────────────────────────────────────┐
│ Fase 0 & 1: Inventário da Codebase & Análise da Transcrição            │
│ ├─ Mapeamento de módulos, Prisma schema, transações e middlewares      │
│ └─ Extração de decisões, restrições, alternativas e fora de escopo     │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ Fase 4: ADRs Primeiro (docs/adrs/ADR-001 a ADR-007)                    │
│ └─ Formalização isolada de cada decisão com trade-offs explícitos      │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ Fase 5: RFC de Arquitetura (docs/RFC.md)                               │
│ └─ Proposta técnica concisa para o time, alternativas e pontos abertos │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ Fase 6: FDD — Feature Design Document (docs/FDD.md)                    │
│ └─ Especificação profunda para implementação: fluxos, contratos, erros │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ Fase 7: PRD — Product Requirements Document (docs/PRD.md)              │
│ └─ Problema de negócio, personas, métricas de sucesso e requisitos RFs │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ Fase 8 & 9: Tracker de Rastreabilidade & README do Processo            │
│ └─ Matriz cruzada de evidências (100% dos itens mapeados a fontes)     │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ Fase 10: Validação Cruzada & Checklist de Consistência SDD             │
│ └─ Eliminação de contradições, conferência de caminhos e integridade   │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Prompts Customizados Utilizados

Abaixo destacam-se dois dos prompts customizados fundamentais formulados durante a condução do processo:

### Prompt 1: Extração de Decisões Arquiteturais e Mapeamento de Trade-offs para ADRs

```markdown
Você é um Staff Engineer / Arquiteto de Software conduzindo a etapa de ADRs em um processo SDD.
Analise o arquivo TRANSCRICAO.md e identifique as decisões arquiteturais fundamentais tomadas pela equipe.
Para cada decisão identificada:
1. Formule um ADR em formato MADR contendo: Status, Contexto, Decisão, Alternativas Consideradas e Consequências (Positivas, Negativas e Trade-offs).
2. Não invente decisões. Se uma ideia foi discutida e rejeitada (ex: disparo HTTP síncrono, Redis Streams, triggers do MySQL, retentativas em 30 min, Exactly-Once), registre-a formalmente como alternativa descartada com a justificativa técnica exata dada pelo participante (com timestamp).
3. Pelo menos um ADR deve correlacionar explicitamente a decisão à estrutura de arquivos e módulos existente em `src/` (ex: `src/modules/orders/order.service.ts`, `src/shared/errors/`, `src/middlewares/auth.middleware.ts`).
4. Salve os arquivos em `docs/adrs/ADR-NNN-titulo-em-kebab-case.md`.
```

### Prompt 2: Especificação de Contratos, Resiliência e Integração de Código para o FDD

```markdown
Você é um Tech Lead responsável por gerar o Feature Design Document (`docs/FDD.md`) implementation-ready para um agente autônomo de IA.
Com base nas decisões dos ADRs (001 a 007) e no código-fonte do repositório base:
1. Especifique os novos modelos Prisma para `prisma/schema.prisma` (`WebhookEndpoint`, `WebhookOutbox`, `WebhookDelivery`, `WebhookDeadLetter`).
2. Modele os diagramas de sequência Mermaid e fluxos numerados para:
   - Inserção atômica na outbox em `OrderService.changeStatus`.
   - Polling loop do worker a cada 2s com cálculo de HMAC-SHA256.
   - Máquina de retry com backoff exponencial (1m, 5m, 30m, 2h, 12h) e transição para DLQ.
   - Replay manual de DLQ restrito a ADMIN e rotação de chaves com grace period de 24h.
3. Descreva os contratos HTTP completos (payloads, headers, status codes) para pelo menos 4 endpoints da API e para a notificação outbound.
4. Crie a matriz de erros com códigos no padrão `WEBHOOK_*` estendendo `AppError`.
5. Na seção "Integração com o sistema existente", cite e descreva a integração com no mínimo 4 arquivos reais existentes no repositório.
```

---

## 5. Iterações e Ajustes Críticos

Durante o ciclo de geração e refinamento dos documentos, foram identificados e ajustados pontos cruciais onde uma leitura superficial da transcrição ou do código poderia induzir a alucinações ou especificações falhas:

1. **Ajuste 1: Snapshot Imutável de Payload vs Renderização Dinâmica no Worker**
   - *Desafio:* Uma abordagem ingênua sugeriria salvar apenas `order_id` na tabela `webhook_outbox` e delegar a montagem do JSON para o worker no instante do envio HTTP.
   - *Correção Crítica:* Ao analisar a discussão de encerramento da call ([09:51] Bruno e Larissa), identificou-se a decisão explícita de gravar um **snapshot JSON completo e imutável** no momento do commit da mudança de status. Isso elimina condições de corrida caso o pedido sofra novas transições antes do worker processar o evento pendente. Formalizado no [ADR-007](docs/adrs/ADR-007-snapshot-de-payload-imutavel-na-persistencia-do-evento.md).
2. **Ajuste 2: Rotação de Segredo HMAC com Grace Period de 24h**
   - *Desafio:* Em uma primeira passada, a rotação de segredo poderia simplesmente sobrescrever a chave antiga, o que causaria quebra imediata de validação nos clientes B2B que ainda não tivessem atualizado suas variáveis de ambiente.
   - *Correção Crítica:* A análise atenta da contribuição da Engenheira de Segurança ([09:21] Sofia) revelou a obrigatoriedade de manter o campo `previousSecret` válido por exatamente 24 horas (`previousSecretExpiresAt`), permitindo transição suave sem indisponibilidade. Formalizado no [ADR-004](docs/adrs/ADR-004-autenticacao-hmac-sha256-com-segredo-rotacionavel-por-endpoint.md) e detalhado no [FDD](docs/FDD.md).
3. **Ajuste 3: Rigor na Separação entre Escopo, Fora de Escopo e Questões em Aberto**
   - *Desafio:* Tendência de modelos de linguagem em transformar qualquer funcionalidade citada na reunião (ex: alertas por e-mail, dashboard frontend, rate limiting de saída) em requisitos do sistema atual.
   - *Correção Crítica:* Auditoria rigorosa contra a transcrição: e-mail foi categorizado formalmente como **Fora de Escopo da Fase 1** ([09:37] Larissa); dashboard foi atribuído ao **time de frontend** fora do escopo do backend ([09:40] Larissa); e rate limiting outbound foi isolado como **Questão em Aberto / Monitorar** ([09:39] Diego) no [RFC](docs/RFC.md) e [PRD](docs/PRD.md).

---

## 6. Como Navegar a Entrega

A estrutura completa dos documentos gerados no repositório segue a hierarquia abaixo:

```
.
├── README.md                                                        # Documentação do processo SDD e visão geral
├── TRANSCRICAO.md                                                   # Transcrição original da reunião técnica
├── prompt-sdd-generator.md                                          # Prompt mestre de governança e validação SDD
├── docs/
│   ├── PRD.md                                                       # Product Requirements Document (Visão de Produto e Negócio)
│   ├── RFC.md                                                       # Request for Comments (Proposta Arquitetural para Revisão)
│   ├── FDD.md                                                       # Feature Design Document (Especificação de Implementação)
│   ├── TRACKER.md                                                   # Matriz de Rastreabilidade Cruzada (Anti-Alucinação)
│   └── adrs/                                                        # Architectural Decision Records
│       ├── README.md                                                # Índice dos ADRs
│       ├── ADR-001-padrao-transactional-outbox-no-mysql.md          # Decisão de Outbox transacional no MySQL
│       ├── ADR-002-worker-desacoplado-com-polling.md                # Decisão de Worker independente com polling de 2s
│       ├── ADR-003-politica-de-retry-com-backoff-exponencial-e-dlq.md # Decisão de 5 retries com backoff e DLQ
│       ├── ADR-004-autenticacao-hmac-sha256-com-segredo-rotacionavel-por-endpoint.md # Decisão de HMAC e rotação 24h
│       ├── ADR-005-garantia-de-entrega-at-least-once-com-deduplicacao-via-event-id.md # Decisão de At-Least-Once
│       ├── ADR-006-reuso-de-padroes-arquiteturais-middlewares-e-erros-da-codebase.md # Decisão de reuso dos padrões
│       └── ADR-007-snapshot-de-payload-imutavel-na-persistencia-do-evento.md # Decisão de snapshot imutável na outbox
```

### Ordem Recomendada de Leitura:
1. **[ADRs (001 a 007)](docs/adrs/):** Compreenda as 7 decisões arquiteturais fundamentais que formam o esqueleto técnico da solução.
2. **[RFC (Request for Comments)](docs/RFC.md):** Analise a proposta técnica concisa, a visão de alto nível, os trade-offs e as alternativas descartadas.
3. **[FDD (Feature Design Document)](docs/FDD.md):** Examine o detalhamento técnico profundo para implementação (modelos de dados, contratos HTTP, fluxos, resiliência, erros e integração com o código existente).
4. **[PRD (Product Requirements Document)](docs/PRD.md):** Valide os objetivos de negócio, personas, métricas quantitativas, requisitos funcionais e critérios de aceitação do produto.
5. **[TRACKER de Rastreabilidade](docs/TRACKER.md):** Verifique a origem e a evidência de cada elemento da documentação ligada à transcrição ou ao código-fonte.

---

## 7. Status da Entrega

```text
DOCUMENTAÇÃO GERADA

✓ docs/PRD.md
✓ docs/RFC.md
✓ docs/FDD.md
✓ docs/TRACKER.md
✓ docs/adrs/ADR-001-padrao-transactional-outbox-no-mysql.md
✓ docs/adrs/ADR-002-worker-desacoplado-com-polling.md
✓ docs/adrs/ADR-003-politica-de-retry-com-backoff-exponencial-e-dlq.md
✓ docs/adrs/ADR-004-autenticacao-hmac-sha256-com-segredo-rotacionavel-por-endpoint.md
✓ docs/adrs/ADR-005-garantia-de-entrega-at-least-once-com-deduplicacao-via-event-id.md
✓ docs/adrs/ADR-006-reuso-de-padroes-arquiteturais-middlewares-e-erros-da-codebase.md
✓ docs/adrs/ADR-007-snapshot-de-payload-imutavel-na-persistencia-do-evento.md
✓ README.md

Total de ADRs: 7 (estruturados no padrão MADR)

Rastreabilidade:
100% dos itens fundamentais identificáveis possuem origem catalogada
51 itens mapeados no TRACKER:
- 78.4% TRANSCRICAO (com timestamp [hh:mm] Nome)
- 21.6% CODIGO (com caminhos reais validados no filesystem)

Validação:
✓ Consistência cruzada total entre PRD, RFC, FDD e ADRs
✓ Caminhos de código existentes 100% validados no repositório
✓ Zero alteração em arquivos de código (src/, prisma/, tests/, package.json)
✓ Requisitos e alternativas rastreáveis

Status:
READY FOR IMPLEMENTATION
```

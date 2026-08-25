# TRACKER — Matriz de Rastreabilidade de Requisitos e Decisões

A tabela abaixo documenta a rastreabilidade completa de requisitos funcionais, requisitos não funcionais, decisões de arquitetura, contratos, integrações, restrições e itens fora de escopo descritos no pacote documental (`docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md` e `docs/adrs/`), correlacionando cada elemento à sua respectiva fonte de evidência (`TRANSCRICAO` com timestamp do participante ou `CODIGO` com o caminho exato do arquivo no repositório).

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| TRK-001 | `docs/PRD.md` | Requisito Funcional | Demanda de clientes B2B (Atlas, MaxDistribuição, Nova Cargo) por notificações em tempo real de mudança de status de pedidos | TRANSCRICAO | `[09:00] Marcos` |
| TRK-002 | `docs/PRD.md` | Requisito Não Funcional | SLA de latência aceitável para entrega de notificações abaixo de 10 segundos | TRANSCRICAO | `[09:02] Marcos` |
| TRK-003 | `docs/PRD.md` | Restrição | Escopo de webhooks restrito a notificações outbound (do OMS para os clientes) | TRANSCRICAO | `[09:02] Sofia` |
| TRK-004 | `docs/adrs/ADR-001-padrao-transactional-outbox-no-mysql.md` | Alternativa | Rejeição de disparo síncrono de HTTP call no fluxo de pedidos por risco de lentidão e rollback | TRANSCRICAO | `[09:04] Bruno` |
| TRK-005 | `docs/adrs/ADR-001-padrao-transactional-outbox-no-mysql.md` | Decisão | Adoção do padrão Transactional Outbox com tabela no MySQL dentro da mesma transação SQL do pedido | TRANSCRICAO | `[09:06] Diego` |
| TRK-006 | `docs/RFC.md` | Alternativa | Rejeição de Redis Streams / mensageria externa por custo e complexidade operacional desnecessária | TRANSCRICAO | `[09:07] Diego` |
| TRK-007 | `docs/FDD.md` | Decisão | Tabela outbox com índices em status e createdAt, processamento em lote e expurgo após 30 dias | TRANSCRICAO | `[09:08] Diego` |
| TRK-008 | `docs/adrs/ADR-002-worker-desacoplado-com-polling.md` | Decisão | Worker em loop de polling a cada 2 segundos para leitura de eventos pendentes | TRANSCRICAO | `[09:09] Diego` |
| TRK-009 | `docs/RFC.md` | Alternativa | Rejeição de triggers MySQL para notificação por ausência de suporte a pub/sub nativo para processos externos | TRANSCRICAO | `[09:09] Diego` |
| TRK-010 | `docs/adrs/ADR-002-worker-desacoplado-com-polling.md` | Decisão | Execução do worker como processo Node.js independente da API (`src/worker.ts`) | TRANSCRICAO | `[09:11] Diego` |
| TRK-011 | `docs/FDD.md` | Integração | Worker instanciando seu próprio PrismaClient conectado ao mesmo banco de dados MySQL | TRANSCRICAO | `[09:11] Bruno` |
| TRK-012 | `docs/adrs/ADR-002-worker-desacoplado-com-polling.md` | Trade-off | Garantia de ordenação de eventos por pedido assegurada por instância única do worker (single-worker) | TRANSCRICAO | `[09:12] Diego` |
| TRK-013 | `docs/adrs/ADR-003-politica-de-retry-com-backoff-exponencial-e-dlq.md` | Decisão | Política de retry com 5 tentativas e backoff exponencial progressivo (1m, 5m, 30m, 2h, 12h) | TRANSCRICAO | `[09:17] Diego` |
| TRK-014 | `docs/RFC.md` | Alternativa | Rejeição de política de retry agressiva com 3 tentativas em 30 minutos por insuficiência para manutenções | TRANSCRICAO | `[09:16] Diego` |
| TRK-015 | `docs/adrs/ADR-003-politica-de-retry-com-backoff-exponencial-e-dlq.md` | Decisão | Tabela dedicada `webhook_dead_letter` (DLQ) para isolar eventos que esgotaram as 5 tentativas | TRANSCRICAO | `[09:18] Diego` |
| TRK-016 | `docs/FDD.md` | Contrato | Endpoint administrativo `POST /admin/webhooks/dead-letter/:id/replay` para replay manual de DLQ | TRANSCRICAO | `[09:18] Diego` |
| TRK-017 | `docs/adrs/ADR-004-autenticacao-hmac-sha256-com-segredo-rotacionavel-por-endpoint.md` | Decisão | Assinatura digital do payload via HMAC-SHA256 transmitida no cabeçalho `X-Signature` | TRANSCRICAO | `[09:20] Sofia` |
| TRK-018 | `docs/adrs/ADR-004-autenticacao-hmac-sha256-com-segredo-rotacionavel-por-endpoint.md` | Decisão | Segredo criptográfico único por endpoint de webhook (proibição de segredo global da plataforma) | TRANSCRICAO | `[09:21] Sofia` |
| TRK-019 | `docs/FDD.md` | Decisão | Rotação de chave secreta com grace period de 24 horas mantendo chave anterior válida | TRANSCRICAO | `[09:21] Sofia` |
| TRK-020 | `docs/PRD.md` | Requisito Não Funcional | Exigência obrigatória de protocolo TLS (`https://`) para cadastro de URLs de webhook | TRANSCRICAO | `[09:23] Sofia` |
| TRK-021 | `docs/PRD.md` | Requisito Não Funcional | Limite estrito de 64 KB de tamanho máximo de payload, rejeitando eventos excedentes | TRANSCRICAO | `[09:24] Diego` |
| TRK-022 | `docs/adrs/ADR-005-garantia-de-entrega-at-least-once-com-deduplicacao-via-event-id.md` | Decisão | Garantia de entrega At-Least-Once com cabeçalho `X-Event-Id` para deduplicação no receptor | TRANSCRICAO | `[09:25] Diego` |
| TRK-023 | `docs/adrs/ADR-006-reuso-de-padroes-arquiteturais-middlewares-e-erros-da-codebase.md` | Decisão | Estrutura do novo módulo em `src/modules/webhooks` seguindo controller, service, repository, routes e schemas | TRANSCRICAO | `[09:27] Bruno` |
| TRK-024 | `docs/adrs/ADR-006-reuso-de-padroes-arquiteturais-middlewares-e-erros-da-codebase.md` | Decisão | Padronização de classes de erro estendendo `AppError` com códigos prefixados com `WEBHOOK_*` | TRANSCRICAO | `[09:28] Bruno` |
| TRK-025 | `docs/FDD.md` | Integração | Reuso do middleware central de erros e logger Pino sem alterações na infraestrutura transversal | TRANSCRICAO | `[09:29] Bruno` |
| TRK-026 | `docs/PRD.md` | Requisito Funcional | Cadastro de webhook via endpoint `POST` com URL, lista de eventos e secret gerada pelo servidor | TRANSCRICAO | `[09:31] Marcos` |
| TRK-027 | `docs/FDD.md` | Contrato | Endpoints de CRUD de webhooks: `GET`, `PATCH`, `DELETE` autenticados via JWT | TRANSCRICAO | `[09:33] Bruno` |
| TRK-028 | `docs/FDD.md` | Decisão | Filtragem de eventos por status na inserção da outbox para evitar gravação de registros inúteis | TRANSCRICAO | `[09:34] Bruno` |
| TRK-029 | `docs/PRD.md` | Requisito Funcional | Consulta de histórico de entregas de webhook com payload, response e tempo (`GET /deliveries`) | TRANSCRICAO | `[09:34] Marcos` |
| TRK-030 | `docs/FDD.md` | Restrição | Replay de DLQ exige obrigatoriamente permissão de role `ADMIN` via middleware `requireRole` | TRANSCRICAO | `[09:36] Sofia` |
| TRK-031 | `docs/PRD.md` | Fora de Escopo | Envio de e-mails para alerta de falhas consecutivas de webhook descartado para fase futura | TRANSCRICAO | `[09:37] Larissa` |
| TRK-032 | `docs/RFC.md` | Questão em Aberto | Rate limiting outbound de envio por domínio de cliente mantido em aberto para observação | TRANSCRICAO | `[09:39] Diego` |
| TRK-033 | `docs/PRD.md` | Fora de Escopo | Desenvolvimento de dashboard visual web descartado do backend (projeto de frontend) | TRANSCRICAO | `[09:40] Larissa` |
| TRK-034 | `docs/FDD.md` | Integração | Função `publishWebhookEvent(tx, order, from, to)` chamada dentro da transação de `changeStatus` | TRANSCRICAO | `[09:41] Bruno` |
| TRK-035 | `docs/FDD.md` | Requisito Não Funcional | Timeout de 10 segundos por chamada HTTP efetuada pelo worker | TRANSCRICAO | `[09:42] Diego` |
| TRK-036 | `docs/FDD.md` | Contrato | Estrutura enxuta de payload com metadados e total_cents, omitindo itens detalhados do pedido | TRANSCRICAO | `[09:43] Diego` |
| TRK-037 | `docs/FDD.md` | Contrato | Cabeçalhos HTTP outbound obrigatórios: `Content-Type`, `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` | TRANSCRICAO | `[09:44] Diego` |
| TRK-038 | `docs/PRD.md` | Critério de Aceitação | Cronograma de desenvolvimento estimado em 3 sprints incluindo 2 dias de auditoria de segurança | TRANSCRICAO | `[09:46] Larissa` |
| TRK-039 | `docs/FDD.md` | Decisão | Identificadores de outbox e eventos utilizando formato UUID v4 padronizado | TRANSCRICAO | `[09:51] Larissa` |
| TRK-040 | `docs/adrs/ADR-007-snapshot-de-payload-imutavel-na-persistencia-do-evento.md` | Decisão | Armazenamento de snapshot JSON imutável do payload na inserção da outbox para evitar race conditions | TRANSCRICAO | `[09:52] Larissa` |
| TRK-041 | `docs/FDD.md` | Integração | Transação atômica `$transaction` no método `changeStatus` de pedidos | CODIGO | `src/modules/orders/order.service.ts` |
| TRK-042 | `docs/FDD.md` | Integração | Máquina de estados e validações de transição de status do pedido (`OrderStatus`) | CODIGO | `src/modules/orders/order.status.ts` |
| TRK-043 | `docs/FDD.md` | Integração | Middlewares de autenticação JWT `authenticate` e controle de acesso por papel `requireRole` | CODIGO | `src/middlewares/auth.middleware.ts` |
| TRK-044 | `docs/FDD.md` | Integração | Middleware global centralizado de captura e formatação de erros `errorMiddleware` | CODIGO | `src/middlewares/error.middleware.ts` |
| TRK-045 | `docs/FDD.md` | Integração | Hierarquia de classes de erro padronizadas `AppError`, `NotFoundError`, `ConflictError`, `ValidationError` | CODIGO | `src/shared/errors/index.ts` |
| TRK-046 | `docs/FDD.md` | Integração | Logger estruturado Pino com regras de mascaramento e redação de segredos `redactPaths` | CODIGO | `src/shared/logger/index.ts` |
| TRK-047 | `docs/FDD.md` | Integração | Factory de conexões de banco de dados e client Prisma `createPrismaClient` | CODIGO | `src/config/database.ts` |
| TRK-048 | `docs/FDD.md` | Integração | Composição de rotas Express no roteador central `/api/v1` em `buildApiRouter` | CODIGO | `src/routes/index.ts` |
| TRK-049 | `docs/FDD.md` | Integração | Injeção de dependências e inicialização do servidor Express em `buildApp` | CODIGO | `src/app.ts` |
| TRK-050 | `docs/FDD.md` | Integração | Schema relacional de banco de dados com entidades `Order`, `Customer`, `User`, `OrderStatusHistory` | CODIGO | `prisma/schema.prisma` |
| TRK-051 | `docs/FDD.md` | Integração | Testes de integração de pedidos e verificação de transições de status com supertest | CODIGO | `tests/orders.test.ts` |

# ADR-006 — Reuso de Padrões Arquiteturais, Middlewares e Erros da Codebase

## Status

Aprovado

## Contexto

A codebase atual do OMS (`order-management-api`) possui uma arquitetura bem definida e padronizada em TypeScript / Node.js. A estrutura é dividida em módulos autocontidos em `src/modules/` (como `auth`, `users`, `customers`, `products`, `orders`), cada um contendo camadas estritas de `controller`, `service`, `repository`, `routes` e `schemas` (validação com Zod).

Além disso, o sistema conta com infraestrutura transversal compartilhada consolidada:
- Tratamento centralizado de erros através da classe base `AppError` em `src/shared/errors/app-error.ts` e suas especializações em `src/shared/errors/http-errors.ts`.
- Middleware global de erros em `src/middlewares/error.middleware.ts` com formatação consistente de respostas JSON e tratamento automático de `ZodError` e `PrismaClientKnownRequestError`.
- Autenticação JWT e controle de autorização baseado em papéis (`ADMIN`, `OPERATOR`) via `authenticate` e `requireRole` em `src/middlewares/auth.middleware.ts`.
- Logging estruturado via Pino em `src/shared/logger/index.ts` com políticas de redação de campos sensíveis (como tokens e senhas).
- Injeção de dependências e composição de rotas centralizada em `src/app.ts` e `src/routes/index.ts`.

A introdução do módulo de webhooks deve respeitar essas diretrizes arquiteturais para evitar fragmentação técnica e dívida técnica.

## Decisão

1. **Novo módulo em conformidade com o padrão:** Criar o diretório `src/modules/webhooks/` contendo:
   - `webhook.repository.ts`: Interações Prisma com tabelas de webhooks (`WebhookEndpoint`, `WebhookOutbox`, `WebhookDelivery`, `WebhookDeadLetter`).
   - `webhook.service.ts`: Regras de negócio de gerenciamento de webhooks, rotação de segredos e reprocessamento de DLQ.
   - `webhook.controller.ts`: Tratamento de requisições HTTP e mapeamento de respostas.
   - `webhook.routes.ts`: Definição de rotas com aplicação de middlewares `authenticate`, `requireRole` e `validate`.
   - `webhook.schemas.ts`: Schemas de validação Zod para payloads, parâmetros e query strings.
   - `webhook.processor.ts` (ou `webhook.worker.ts`): Lógica de execução do loop de polling, despacho HTTP, cálculo de HMAC e retentativas.
2. **Padronização de códigos de erro (`WEBHOOK_*`):** Estender as classes de erro de `src/shared/errors/` mantendo códigos com prefixo `WEBHOOK_` (ex: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_PAYLOAD_TOO_LARGE`, `WEBHOOK_DEAD_LETTER_NOT_FOUND`, `WEBHOOK_INACTIVE`).
3. **Reaproveitamento integral de middlewares:**
   - Utilizar o `authenticate` em todas as rotas de gerenciamento de webhooks.
   - Utilizar o `requireRole('ADMIN')` para endpoints de auditoria e replay de DLQ (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`).
   - Confiar no `errorMiddleware` existente para captura e serialização automática de exceções.
4. **Logging estruturado via Pino:** O worker e os controllers utilizarão a instância única de `logger` de `src/shared/logger/index.ts`, garantindo que chaves secretas (`secret`, `currentSecret`, `previousSecret`) sejam incluídas nas regras de redação (`redactPaths`).
5. **Entrypoint do worker desacoplado:** Implementar `src/worker.ts` espelhando a simplicidade e os hooks de graceful shutdown de `src/server.ts`.

## Alternativas Consideradas

### 1. Introdução de frameworks/bibliotecas de filas externas (ex: BullMQ / NestJS)
- **Descrição:** Adicionar bibliotecas adicionais como BullMQ ou migrar a estrutura do projeto para um framework com injeção de dependência complexa.
- **Motivo do descarte:** Violaria a homogeneidade da base de código, introduzindo dependências externas (Redis) desnecessárias e aumentando a carga cognitiva da equipe.

### 2. Criação de microsserviço completamente separado em outro repositório
- **Descrição:** Separar o sistema de webhooks em uma nova aplicação independente.
- **Motivo do descarte:** Aumentaria drasticamente a complexidade de deploy, CI/CD, sincronização de schemas e manutenção para um time pequeno, além de inviabilizar a transação atômica da outbox no MySQL com o módulo de pedidos.

## Consequências

### Positivas
- **Curva de aprendizado zero para a equipe:** Qualquer engenheiro familiarizado com os módulos de `orders` ou `customers` compreenderá imediatamente a estrutura de `webhooks`.
- **Manutenibilidade e consistência:** Mensagens de erro, logs, contratos de resposta e segurança seguem exatamente o mesmo formato em toda a API.
- **Segurança integrada:** Reaproveitamento imediato da infraestrutura de autenticação JWT e autorização por role já testada.

### Negativas
- **Acoplamento ao design da aplicação monolítica modular:** Mudanças transversais na assinatura de erros ou middlewares impactam conjuntamente o módulo de webhooks.

### Trade-offs
- Prioriza-se a consistência arquitetural, a simplicidade de manutenção e a velocidade de entrega do time sobre a experimentação de novas ferramentas ou frameworks isolados.

# FDD — Feature Design Document: Sistema de Webhooks de Notificação de Pedidos

## 1. Contexto e Motivação Técnica

A plataforma OMS (`order-management-api`) opera como o núcleo transacional de gestão de pedidos, controlando transições de estado, inventário de estoque e auditoria. Clientes corporativos B2B necessitam ser notificados em tempo real sobre mudanças no ciclo de vida dos seus pedidos sem incorrer no custo e na latência de consultas periódicas por polling (`GET /api/v1/orders`).

Este documento especifica a engenharia detalhada do subsistema de webhooks, garantindo que o desenvolvimento possa ser executado de forma inequívoca por agentes de IA ou engenheiros de software, respeitando os padrões de arquitetura, segurança e resiliência estabelecidos nos ADRs de 001 a 007.

---

## 2. Objetivos Técnicos

1. **Desacoplamento Transacional Total:** Garantir que o envio de requisições HTTP externas nunca ocorra dentro do ciclo de vida das transações SQL do banco de dados principal.
2. **Atomicidade de Notificação:** Assegurar que nenhum status de pedido mude sem que o respectivo evento seja registrado na outbox (zero perda de eventos em falhas de processo).
3. **Latência de Notificação:** Despachar notificações para os clientes B2B em menos de 10 segundos no pior caso (meta operacional de 2 a 3 segundos).
4. **Resiliência e Recuperabilidade:** Suportar quedas transitórias de clientes de até ~15 horas via backoff exponencial e prover recuperação auditada via Dead Letter Queue.
5. **Autenticidade e Não-Repúdio:** Prover assinatura HMAC-SHA256 por endpoint e rotação suave de chaves com 24h de transição sem downtime.
6. **Harmonia com a Codebase:** Seguir estritamente as convenções de módulos, schemas Zod, classes de erro `AppError` e logging estruturado com Pino.

---

## 3. Escopo e Exclusões

### 3.1. Em Escopo
- Modelagem de dados Prisma para endpoints, outbox, histórico de entregas e DLQ.
- Publicador atômico de eventos integrado à transação de `OrderService.changeStatus`.
- Processo worker isolado em loop de polling contínuo (2s) com controle de concorrência e graceful shutdown.
- Motor de cálculo de assinatura digital HMAC-SHA256 com cabeçalhos de segurança padronizados.
- Máquina de retentativas com backoff exponencial em 5 níveis (1m, 5m, 30m, 2h, 12h) e transição para DLQ.
- Endpoints REST completos para CRUD de webhooks por cliente e rotação de segredo criptográfico.
- Endpoint de auditoria de histórico de entregas (`GET /api/v1/webhooks/:id/deliveries`).
- Endpoint administrativo protegido (`requireRole('ADMIN')`) para replay de mensagens da DLQ.

### 3.2. Exclusões Explícitas (Fora de Escopo)
- **Webhooks Inbound:** Recepção de webhooks de sistemas terceiros em direção ao OMS (apenas outbound está no escopo).
- **Disparo de E-mails / SMS:** Notificações alternativas de alerta ao cliente em caso de endpoint falho (adiado para Fase 2).
- **Dashboard Web / Interface UI:** Desenvolvimento de telas (responsabilidade do time de frontend consumidor da API).
- **Garantia Exactly-Once:** O sistema fornece garantia At-Least-Once; o cliente deve deduplicar via `X-Event-Id`.
- **Rate Limiting Outbound Ativo:** Controle de vazão por domínio externo (classificado como item de monitoramento futuro).

---

## 4. Arquitetura da Solução e Componentes

### 4.1. Estrutura de Arquivos e Módulos

O subsistema será organizado estritamente na estrutura modular da aplicação:

```
src/
├── worker.ts                                   # Entrypoint do processo worker de background
└── modules/
    └── webhooks/
        ├── webhook.repository.ts              # Acesso a dados via Prisma (Endpoints, Outbox, Deliveries, DLQ)
        ├── webhook.service.ts                 # Regras de negócio de CRUD, rotação de chave e replay de DLQ
        ├── webhook.controller.ts              # Controllers HTTP Express
        ├── webhook.routes.ts                  # Rotas REST e amarração de middlewares (auth, validate, requireRole)
        ├── webhook.schemas.ts                 # Schemas de validação Zod (params, body, query)
        ├── webhook.processor.ts               # Core do worker: polling, fetch HTTP, HMAC, retry e DLQ
        ├── webhook.publisher.ts               # Função utilitária publishWebhookEvent(tx, ...)
        └── webhook.errors.ts                  # Classes de erro especializadas com prefixo WEBHOOK_*
```

### 4.2. Modelagem de Dados (Prisma Schema)

Novas entidades a serem adicionadas em `prisma/schema.prisma`:

```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  DELIVERED
  FAILED
}

enum WebhookDeliveryStatus {
  SUCCESS
  FAILED
}

model WebhookEndpoint {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(500)
  currentSecret           String    @db.VarChar(128)
  previousSecret          String?   @db.VarChar(128)
  previousSecretExpiresAt DateTime?
  events                  Json      // Array de status monitorados: ["PAID", "SHIPPED", ...]
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer                Customer  @relation(fields: [customerId], references: [id], onDelete: Cascade)
  outboxEvents            WebhookOutbox[]
  deliveries              WebhookDelivery[]
  deadLetters             WebhookDeadLetter[]

  @@index([customerId])
  @@index([active])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id           String              @id @default(uuid()) @db.Char(36)
  endpointId   String              @db.Char(36)
  eventId      String              @unique @db.Char(36) // UUID público transmitido no X-Event-Id
  eventType    String              @db.VarChar(100)    // Ex: "order.status_changed"
  payload      Json                                    // Snapshot imutável dos dados do evento
  status       WebhookOutboxStatus @default(PENDING)
  attemptCount Int                 @default(0)
  nextRetryAt  DateTime            @default(now())
  lastError    String?             @db.Text
  createdAt    DateTime            @default(now())
  updatedAt    DateTime            @updatedAt

  endpoint     WebhookEndpoint     @relation(fields: [endpointId], references: [id], onDelete: Cascade)

  @@index([status, nextRetryAt])
  @@index([endpointId])
  @@index([createdAt])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id             String                @id @default(uuid()) @db.Char(36)
  endpointId     String                @db.Char(36)
  eventId        String                @db.Char(36)
  attemptNumber  Int
  statusCode     Int?
  requestHeaders Json
  requestBody    Json
  responseBody   String?               @db.Text
  durationMs     Int
  status         WebhookDeliveryStatus
  errorMessage   String?               @db.Text
  deliveredAt    DateTime              @default(now())

  endpoint       WebhookEndpoint       @relation(fields: [endpointId], references: [id], onDelete: Cascade)

  @@index([endpointId])
  @@index([eventId])
  @@index([deliveredAt])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id             String    @id @default(uuid()) @db.Char(36)
  endpointId     String    @db.Char(36)
  eventId        String    @db.Char(36)
  eventType      String    @db.VarChar(100)
  payload        Json
  totalAttempts  Int       @default(5)
  lastError      String?   @db.Text
  failedAt       DateTime  @default(now())
  replayedAt     DateTime?
  replayedById   String?   @db.Char(36)

  endpoint       WebhookEndpoint @relation(fields: [endpointId], references: [id], onDelete: Cascade)
  replayedBy     User?           @relation(fields: [replayedById], references: [id])

  @@index([endpointId])
  @@index([eventId])
  @@index([failedAt])
  @@map("webhook_dead_letter")
}
```

---

## 5. Fluxos Detalhados de Execução

### 5.1. Fluxo 1: Publicação Transacional do Evento (`OrderService.changeStatus`)

```mermaid
sequenceDiagram
    autonumber
    actor Client as Cliente / Operador
    participant API as OrderController
    participant Service as OrderService
    participant Publisher as WebhookPublisher
    participant DB as MySQL ($transaction)

    Client->>API: PATCH /api/v1/orders/:id/status { toStatus: "PAID" }
    API->>Service: changeStatus(id, input, userId)
    Service->>DB: prisma.$transaction(async (tx) => ...)
    Note over Service,DB: 1. Valida transição e debita/repõe estoque<br/>2. tx.order.update(...)<br/>3. tx.orderStatusHistory.create(...)
    Service->>Publisher: publishWebhookEvent(tx, order, fromStatus, toStatus)
    Publisher->>DB: tx.webhookEndpoint.findMany(where: customerId, active: true)
    Note over Publisher: Filtra endpoints que possuem toStatus em `events`
    loop Para cada endpoint cadastrado
        Publisher->>DB: tx.webhookOutbox.create(eventId, endpointId, snapshotPayload)
    end
    DB-->>Service: Commit da transação ACID
    Service-->>API: Pedido atualizado
    API-->>Client: 200 OK
```

#### Sequência Numerada:
1. O controlador recebe a requisição de alteração de status e invoca `OrderService.changeStatus`.
2. A transação SQL (`tx`) é aberta pelo Prisma.
3. As validações de negócio, atualização da tabela `orders`, auditoria em `order_status_history` e mutações de estoque são executadas.
4. O `OrderService` invoca `publishWebhookEvent(tx, order, fromStatus, toStatus)`.
5. A função consulta na mesma transação os `WebhookEndpoint` ativos para aquele `customerId`.
6. Para cada endpoint cuja lista `events` contenha o `toStatus`:
   - Monta o snapshot imutável de payload com tamanho auditado (< 64 KB).
   - Insere um registro na tabela `webhook_outbox` com status `PENDING`, `attemptCount = 0` e `nextRetryAt = now()`.
7. O commit da transação SQL é concluído. Se qualquer etapa falhar, ocorre rollback completo.

---

### 5.2. Fluxo 2: Loop de Processamento e Despacho pelo Worker

```mermaid
sequenceDiagram
    autonumber
    participant Worker as WebhookProcessor (src/worker.ts)
    participant DB as MySQL
    participant Crypto as Crypto Module (Node.js)
    participant Receiver as Cliente B2B Endpoint

    loop A cada 2000 ms (Polling Loop)
        Worker->>DB: SELECT * FROM webhook_outbox WHERE status = 'PENDING' AND nextRetryAt <= NOW() LIMIT 50
        alt Nenhum evento pendente
            Note over Worker: Aguarda 2s até o próximo ciclo
        else Eventos encontrados
            loop Para cada evento
                Worker->>Crypto: HMAC-SHA256(rawBody, endpoint.currentSecret)
                Worker->>Receiver: POST url (Timeout: 10s, Headers: X-Signature, X-Event-Id...)
                alt Resposta 2xx recebida
                    Worker->>DB: INSERT INTO webhook_deliveries (status: SUCCESS, durationMs...)
                    Worker->>DB: UPDATE webhook_outbox SET status = 'DELIVERED'
                else Erro de Rede / Timeout / Status HTTP != 2xx
                    Note over Worker: Avalia política de retentativa (ADR-003)
                    alt attemptCount < 5
                        Worker->>DB: INSERT INTO webhook_deliveries (status: FAILED...)
                        Worker->>DB: UPDATE webhook_outbox SET attemptCount++, nextRetryAt = NOW() + backoff
                    else attemptCount >= 5 (Esgotado)
                        Worker->>DB: INSERT INTO webhook_dead_letter (...)
                        Worker->>DB: UPDATE webhook_outbox SET status = 'FAILED'
                    end
                end
            end
        end
    end
```

#### Sequência Numerada:
1. O processo `src/worker.ts` aciona a cada 2000 ms o método `processPendingEvents()`.
2. Executa consulta indexada na tabela `webhook_outbox` buscando registros onde `status = 'PENDING'` e `nextRetryAt <= NOW()`, limitando em lotes de 50 registros.
3. Para cada evento:
   - Recupera os dados do endpoint (`url`, `currentSecret`, `active`).
   - Se o endpoint estiver inativo (`active = false`), marca o evento na outbox como `FAILED` com log correspondente.
   - Gera o timestamp ISO 8601 corrente.
   - Calcula o hash hexadecimal HMAC-SHA256 sobre a string JSON do corpo da requisição utilizando a `currentSecret`.
   - Executa a chamada HTTP `POST` utilizando `fetch` configurado com `AbortController` para estrito timeout de 10.000 ms.
4. Se o endpoint responder com código HTTP `2xx` (sucesso):
   - Grava auditoria em `webhook_deliveries` com status `SUCCESS` e o tempo decorrido em milissegundos (`durationMs`).
   - Atualiza o registro em `webhook_outbox` para `status = 'DELIVERED'`.
5. Se a chamada falhar (timeout, erro de DNS/conexão ou código HTTP 4xx/5xx):
   - Grava registro de auditoria da tentativa em `webhook_deliveries` com status `FAILED` e detalhes do erro.
   - Incrementa `attemptCount`.
   - Se `attemptCount < 5`: calcula o próximo horário de tentativa (`nextRetryAt`) somando o intervalo de backoff (1m, 5m, 30m, 2h, 12h) e mantém o status como `PENDING`.
   - Se `attemptCount >= 5`: remove/marca o registro como `FAILED` na outbox e insere os dados na tabela `webhook_dead_letter` com o histórico de erros.

---

### 5.3. Fluxo 3: Replay Manual de Evento da DLQ (Admin)

1. Usuário autenticado com role `ADMIN` envia requisição `POST /api/v1/admin/webhooks/dead-letter/:id/replay`.
2. O middleware `requireRole('ADMIN')` valida a permissão.
3. O `WebhookService` localiza o registro na tabela `webhook_dead_letter`.
4. Em transação de banco:
   - Reinserir o evento na tabela `webhook_outbox` com novo UUID de evento (ou preservando o `eventId` original para rastreabilidade), `status = 'PENDING'`, `attemptCount = 0` e `nextRetryAt = NOW()`.
   - Atualiza `replayedAt = NOW()` e `replayedById = req.user.id` no registro da DLQ para fins de auditoria de segurança.
5. O worker processará o evento automaticamente no ciclo de polling subsequente.

---

### 5.4. Fluxo 4: Rotação de Segredo HMAC com Grace Period de 24h

1. O cliente requisita a rotação de segredo via `POST /api/v1/webhooks/:id/rotate-secret`.
2. O `WebhookService`:
   - Gera um novo segredo criptográfico aleatório de 32 bytes hexadecimais (`crypto.randomBytes(32).toString('hex')`).
   - Move o valor anterior de `currentSecret` para o campo `previousSecret`.
   - Define `previousSecretExpiresAt = NOW() + 24 horas`.
   - Define `currentSecret` com o novo valor gerado.
   - Persiste as alterações no banco de dados.
3. O response retorna a nova chave secreta e a data exata de expiração da chave anterior.
4. O worker passa a assinar novas mensagens prioritariamente com a `currentSecret`. Clientes receptores podem validar assinaturas contra ambas as chaves durante as 24 horas de transição.

---

## 6. Contratos Públicos da API

Todos os endpoints utilizam o prefixo global `/api/v1` e exigem cabeçalho `Authorization: Bearer <JWT_TOKEN>`.

### 6.1. Contrato 1: Cadastro de Endpoint de Webhook
- **Método:** `POST`
- **Path:** `/api/v1/customers/:customerId/webhooks`
- **Autenticação:** Obrigatória (`authenticate`)
- **Headers:** `Content-Type: application/json`
- **Regras de Negócio:**
  - Valida se o `customerId` existe no banco.
  - URL deve ser obrigatoriamente HTTPS.
  - A chave secreta é gerada automaticamente pelo servidor (não fornecida pelo cliente).
  - Array `events` deve conter valores válidos do enum `OrderStatus` (`PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`).

#### Request Body Exemplo:
```json
{
  "url": "https://api.atlascomercial.com.br/webhooks/orders",
  "events": ["PAID", "PROCESSING", "SHIPPED", "DELIVERED", "CANCELLED"]
}
```

#### Response (201 Created):
```json
{
  "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "customerId": "c7a8b9e1-2f3a-4b5c-8d9e-0f1a2b3c4d5e",
  "url": "https://api.atlascomercial.com.br/webhooks/orders",
  "secret": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5",
  "events": ["PAID", "PROCESSING", "SHIPPED", "DELIVERED", "CANCELLED"],
  "active": true,
  "createdAt": "2026-05-21T10:00:00.000Z",
  "updatedAt": "2026-05-21T10:00:00.000Z"
}
```

---

### 6.2. Contrato 2: Listagem de Webhooks por Cliente
- **Método:** `GET`
- **Path:** `/api/v1/customers/:customerId/webhooks`
- **Autenticação:** Obrigatória (`authenticate`)
- **Headers:** `Accept: application/json`
- **Segurança:** Por segurança, os campos `currentSecret` e `previousSecret` são omitidos na listagem.

#### Response (200 OK):
```json
[
  {
    "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "customerId": "c7a8b9e1-2f3a-4b5c-8d9e-0f1a2b3c4d5e",
    "url": "https://api.atlascomercial.com.br/webhooks/orders",
    "events": ["PAID", "SHIPPED", "DELIVERED"],
    "active": true,
    "hasPreviousSecretActive": false,
    "createdAt": "2026-05-21T10:00:00.000Z",
    "updatedAt": "2026-05-21T10:00:00.000Z"
  }
]
```

---

### 6.3. Contrato 3: Atualização de Webhook Endpoint
- **Método:** `PATCH`
- **Path:** `/api/v1/webhooks/:id`
- **Autenticação:** Obrigatória (`authenticate`)
- **Headers:** `Content-Type: application/json`

#### Request Body Exemplo:
```json
{
  "url": "https://api.atlascomercial.com.br/v2/webhooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true
}
```

#### Response (200 OK):
```json
{
  "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "customerId": "c7a8b9e1-2f3a-4b5c-8d9e-0f1a2b3c4d5e",
  "url": "https://api.atlascomercial.com.br/v2/webhooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "updatedAt": "2026-05-21T11:30:00.000Z"
}
```

---

### 6.4. Contrato 4: Remoção de Webhook Endpoint
- **Método:** `DELETE`
- **Path:** `/api/v1/webhooks/:id`
- **Autenticação:** Obrigatória (`authenticate`)
- **Response:** `204 No Content`

---

### 6.5. Contrato 5: Rotação de Segredo Criptográfico
- **Método:** `POST`
- **Path:** `/api/v1/webhooks/:id/rotate-secret`
- **Autenticação:** Obrigatória (`authenticate`)
- **Regras:** O segredo anterior permanece válido para o cliente por exatamente 24 horas.

#### Response (200 OK):
```json
{
  "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "newSecret": "f1e2d3c4b5a6f1e2d3c4b5a6f1e2d3c4b5a6f1e2d3c4b5a6f1e2d3c4b5a6f1e2",
  "previousSecretExpiresAt": "2026-05-22T12:00:00.000Z",
  "message": "Secret rotated successfully. Previous secret remains valid for verification for 24 hours."
}
```

---

### 6.6. Contrato 6: Histórico de Entregas (`Deliveries`)
- **Método:** `GET`
- **Path:** `/api/v1/webhooks/:id/deliveries?page=1&pageSize=20`
- **Autenticação:** Obrigatória (`authenticate`)

#### Response (200 OK):
```json
{
  "data": [
    {
      "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
      "eventId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "attemptNumber": 1,
      "statusCode": 200,
      "status": "SUCCESS",
      "durationMs": 142,
      "errorMessage": null,
      "deliveredAt": "2026-05-21T12:05:02.142Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

---

### 6.7. Contrato 7: Replay Manual de DLQ (Administrador)
- **Método:** `POST`
- **Path:** `/api/v1/admin/webhooks/dead-letter/:id/replay`
- **Autenticação:** Obrigatória (`authenticate` + `requireRole('ADMIN')`)

#### Response (200 OK):
```json
{
  "success": true,
  "deadLetterId": "d1e2f3a4-b5c6-7a8b-9c0d-1e2f3a4b5c6e",
  "outboxId": "8f7e6d5c-4b3a-2a1f-0e9d-8c7b6a5f4e3d",
  "replayedAt": "2026-05-21T14:20:00.000Z",
  "replayedBy": "usr-admin-001",
  "message": "Event re-enqueued to outbox with PENDING status"
}
```

---

## 7. Contrato Outbound (Notificação Enviada ao Cliente)

O worker executará uma chamada HTTP para a URL cadastrada com as seguintes especificações:

- **Método:** `POST`
- **URL:** `<webhook_endpoint_url>` (Obrigatoriamente HTTPS)
- **Timeout:** 10.000 ms (10 segundos)
- **Cabeçalhos HTTP Obrigatórios:**
  - `Content-Type: application/json`
  - `User-Agent: OMS-Webhook-Notifier/1.0`
  - `X-Event-Id: <UUIDv4>` (ex: `f47ac10b-58cc-4372-a567-0e02b2c3d479`)
  - `X-Webhook-Id: <UUIDv4>` (ex: `9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d`)
  - `X-Timestamp: <ISO_8601_UTC>` (ex: `2026-05-21T12:05:02.000Z`)
  - `X-Signature: <HEX_STRING>` (HMAC-SHA256 calculado sobre o raw body string com a `currentSecret`)

#### Payload JSON Enviado (Snapshot Imutável):
```json
{
  "event_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "event_type": "order.status_changed",
  "timestamp": "2026-05-21T12:05:02.000Z",
  "data": {
    "order_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "order_number": "ORD-000128",
    "customer_id": "c7a8b9e1-2f3a-4b5c-8d9e-0f1a2b3c4d5e",
    "from_status": "PENDING",
    "to_status": "PAID",
    "total_cents": 18500,
    "notes": "Entrega expressa solicitada"
  }
}
```

---

## 8. Matriz de Erros do Módulo Webhooks

Todos os erros operam em harmonia com a classe base `AppError` de `src/shared/errors/app-error.ts` e utilizam o prefixo padronizado `WEBHOOK_*`:

| Classe de Erro | Código (`errorCode`) | HTTP Status | Causa / Condição |
|---|---|---|---|
| `NotFoundError` | `WEBHOOK_NOT_FOUND` | 404 | Webhook endpoint não localizado pelo ID informado. |
| `ValidationError` | `WEBHOOK_INVALID_URL` | 400 | URL informada não é válida ou utiliza protocolo inseguro (`http://` em vez de `https://`). |
| `ValidationError` | `WEBHOOK_INVALID_EVENTS` | 400 | Array de eventos contém valores inexistentes no enum `OrderStatus` ou está vazio. |
| `UnprocessableEntityError`| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | Payload serializado excedeu o limite máximo de 64 KB (65.536 bytes). |
| `ConflictError` | `WEBHOOK_INACTIVE` | 409 | Tentativa de despachar notificação para endpoint desativado administrativamente. |
| `NotFoundError` | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Registro de DLQ não localizado para a operação de replay solicitada. |
| `ConflictError` | `WEBHOOK_ALREADY_REPLAYED` | 409 | Evento de DLQ já foi reenfileirado anteriormente. |
| `UnauthorizedError` | `UNAUTHORIZED` | 401 | Token JWT ausente, expirado ou inválido na requisição da API. |
| `ForbiddenError` | `FORBIDDEN` | 403 | Usuário não possui perfil `ADMIN` para acessar rotas administrativas de DLQ. |

---

## 9. Estratégias de Resiliência

### 9.1. Tabela de Progressão de Backoff Exponencial
Quando uma tentativa de entrega falha (código != 2xx ou timeout), o horário da próxima tentativa (`nextRetryAt`) é calculado somando o delay à data atual:

| Tentativa | Intervalo de Espera | Tempo Acumulado Desde a Falha Inicial | Ação em Caso de Falha |
|---|---|---|---|
| **Envio 1** | Imediato (no polling corrente) | 0 min | Agenda Retry 1 para +1 minuto |
| **Retry 1** | 1 minuto | 1 min | Agenda Retry 2 para +5 minutos |
| **Retry 2** | 5 minutos | 6 min | Agenda Retry 3 para +30 minutos |
| **Retry 3** | 30 minutos | 36 min | Agenda Retry 4 para +2 horas |
| **Retry 4** | 2 horas | 2h 36 min | Agenda Retry 5 para +12 horas |
| **Retry 5** | 12 horas | **14h 36 min** | Esgotado: Transfere para `webhook_dead_letter` |

### 9.2. Proteção contra Timeouts e Esgotamento de Recursos
- Cada requisição outbound possui timeout rigoroso de **10 segundos** gerenciado via `AbortSignal.timeout(10000)`.
- O worker limita a concorrência máxima de requisições simultâneas por lote (batch size padrão de 50 eventos) para proteger o event-loop do Node.js e a tabela de conexões do sistema operacional.

### 9.3. Graceful Shutdown
O worker intercepta os sinais `SIGINT` e `SIGTERM`:
1. Sinaliza para o loop de polling interromper novas leituras.
2. Aguarda o término das requisições HTTP em voo do lote corrente (com timeout limite de 15 segundos).
3. Fecha a conexão do `PrismaClient` via `await prisma.$disconnect()`.
4. Finaliza o processo com `process.exit(0)`.

---

## 10. Observabilidade (Métricas, Logs e Tracing)

### 10.1. Logs Estruturados (Pino)
O subsistema utiliza a instância central de `logger` (`src/shared/logger/index.ts`), emitindo eventos em formato JSON estruturado com os seguintes identificadores:

```typescript
logger.info({
  event: 'webhook_delivery_success',
  webhookId: endpoint.id,
  eventId: outbox.eventId,
  customerId: endpoint.customerId,
  attemptNumber: outbox.attemptCount + 1,
  statusCode: response.status,
  durationMs: 145,
}, 'Webhook delivered successfully');
```

- **Redação Automática:** As regras em `redactPaths` em `src/shared/logger/index.ts` são atualizadas para ocultar `*.currentSecret`, `*.previousSecret` e `*.secret`.

### 10.2. Métricas Chave de Operação
O worker computa métricas operacionais para exposição/monitoramento:
- `webhooks_outbox_pending_count`: Número de eventos aguardando despacho na outbox.
- `webhooks_dispatched_total{status="success|failed"}`: Total de tentativas de entrega.
- `webhooks_delivery_duration_seconds{status="2xx|4xx|5xx|timeout"}`: Histograma de latência de resposta dos clientes.
- `webhooks_dead_letter_total`: Contador de eventos que esgotaram as 5 tentativas e entraram na DLQ.

### 10.3. Tracing e Correlação
O cabeçalho `X-Event-Id` é propagado em todos os logs, permitindo rastrear o ciclo de vida completo: desde a transição de status em `OrderService`, passando pela inserção na outbox, tentativas de envio e auditoria na tabela `webhook_deliveries`.

---

## 11. Integração com o Sistema Existente

Esta seção detalha a integração com **7 caminhos reais** da base de código existente:

### 1. `src/modules/orders/order.service.ts`
- **Responsabilidade Atual:** Executa `changeStatus` controlando transição de status, débito/reposição de estoque e histórico dentro de `this.prisma.$transaction(async (tx) => ...)`.
- **Integração Necessária:** Ao final da transação de `changeStatus`, após a criação do histórico em `tx.orderStatusHistory.create`, invocar a função `publishWebhookEvent(tx, refreshedOrder, from, to)`.
- **Comportamento Preservado:** A atomicidade transacional e as validações de estoque permanecem 100% inalteradas. Se a inserção na outbox falhar, toda a transição de status sofre rollback.

### 2. `src/modules/orders/order.status.ts`
- **Responsabilidade Atual:** Define a máquina de estados finita do pedido (`OrderStatus`), transições permitidas (`canTransition`) e regras de estoque (`shouldDebitStock`, `shouldReplenishStock`).
- **Integração Necessária:** Utilizar o enum `OrderStatus` para tipagem estrita da lista de eventos aceitos pelos endpoints de webhooks em `webhook.schemas.ts` e no filtro de publicação.
- **Comportamento Preservado:** A tabela de transições válidas de status é a única fonte da verdade para eventos emitidos pelo sistema.

### 3. `src/routes/index.ts` e `src/app.ts`
- **Responsabilidade Atual:** `buildControllers` monta e injeta dependências dos módulos; `buildApiRouter` conecta as rotas sob o prefixo `/api/v1`.
- **Integração Necessária:** Instanciar `WebhookRepository`, `WebhookService` e `WebhookController` em `buildControllers` e registrar o roteador `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))` em `src/routes/index.ts`.
- **Comportamento Preservado:** Injeção limpa de dependências e roteamento centralizado sem efeitos colaterais nos módulos de `users`, `auth`, `customers`, `products` e `orders`.

### 4. `src/middlewares/auth.middleware.ts`
- **Responsabilidade Atual:** Provê `authenticate` para validação de tokens JWT Bearer e `requireRole(...roles)` para controle de acesso por papel (`ADMIN`, `OPERATOR`).
- **Integração Necessária:** Aplicar `authenticate` em todas as rotas de webhooks e `requireRole('ADMIN')` na rota de replay de DLQ (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`).
- **Comportamento Preservado:** Contrato de autenticação unificado e segurança baseada em papéis idêntica ao restante da aplicação.

### 5. `src/middlewares/error.middleware.ts` e `src/shared/errors/`
- **Responsabilidade Atual:** Captura global de exceções formatando respostas JSON padronizadas para instâncias de `AppError`, `ZodError` e erros conhecidos do Prisma (`P2002`, `P2025`).
- **Integração Necessária:** Criar classes de erro em `webhook.errors.ts` estendendo `NotFoundError`, `ConflictError`, `ValidationError` e `UnprocessableEntityError` com códigos no formato `WEBHOOK_*`.
- **Comportamento Preservado:** Nenhuma alteração necessária no `errorMiddleware`; ele capturará automaticamente os novos erros de webhook serializando-os no padrão da API.

### 6. `src/shared/logger/index.ts`
- **Responsabilidade Atual:** Instância única de logger Pino com timestamps ISO, formatação pretty em desenvolvimento e regras de redação de campos confidenciais (`redactPaths`).
- **Integração Necessária:** Utilizar a instância `logger` em `src/worker.ts` e `webhook.processor.ts` para logs de envio, retry e DLQ, adicionando `*.currentSecret` e `*.previousSecret` nas regras de redação.
- **Comportamento Preservado:** Formato padronizado de logs estruturados em stdout/stderr para monitoramento em produção.

### 7. `src/config/database.ts` e `prisma/schema.prisma`
- **Responsabilidade Atual:** Exporta a factory `createPrismaClient()` e a instância singleton `prisma` conectadas ao MySQL.
- **Integração Necessária:** O worker em `src/worker.ts` usará `createPrismaClient()` para obter sua própria conexão isolada com o banco. O schema receberá as tabelas `webhook_endpoints`, `webhook_outbox`, `webhook_deliveries` e `webhook_dead_letter`.
- **Comportamento Preservado:** Reuso das configurações de conexão `DATABASE_URL` e do ciclo de vida de conexão do Prisma.

---

## 12. Dependências e Compatibilidade

- **Runtime:** Node.js >= 20 (suporte nativo a `fetch`, `AbortSignal.timeout`, `crypto.randomBytes`).
- **Linguagem:** TypeScript 5.6+ com target ESM (`"type": "module"`).
- **Banco de Dados:** MySQL 8.0+ com Prisma ORM 5.22.
- **Bibliotecas:** Express 4.21, Zod 3.23, Pino 9.5, jsonwebtoken 9.0, uuid 11.0.

---

## 13. Critérios de Aceite Técnicos e Validação

1. **Testes Unitários:**
   - Cálculo de assinatura HMAC-SHA256 validado contra vetores de teste conhecidos.
   - Cálculo de backoff exponencial e agendamento de `nextRetryAt` cobrindo as 5 tentativas.
   - Schemas Zod rejeitando URLs HTTP, payloads inválidos e eventos desconhecidos.
2. **Testes de Integração (Supertest + Mock HTTP Server):**
   - Transição `changeStatus` gera com sucesso registro atômico na tabela `webhook_outbox`.
   - CRUD de webhooks por cliente opera com validação de permissões JWT.
   - Rotação de chave atualiza `currentSecret` e mantém `previousSecret` com expiração em 24h.
   - Simulação de worker processando evento com mock de servidor HTTP retornando `200 OK` (marca `DELIVERED`).
   - Simulação de worker com mock retornando `500 Internal Server Error` por 5 tentativas sucessivas (move para `webhook_dead_letter`).
   - Replay de DLQ re-enfileira o evento na outbox com sucesso exigindo role `ADMIN`.
3. **Validação de Não-Regressão:**
   - Todos os testes existentes em `tests/orders.test.ts` e `tests/auth.test.ts` continuam passando integralmente.

---

## 14. Riscos Técnicos e Mitigação

| Risco Técnico | Probabilidade | Impacto | Estratégia de Mitigação |
|---|---|---|---|
| **Esgotamento de conexões MySQL pelo Worker** | Baixa | Alto | Worker utiliza pool de conexões Prisma controlado e queries em lotes com intervalos fixos de 2 segundos. |
| **Thundering Herd em caso de recuperação em massa de clientes** | Média | Médio | O backoff exponencial espaça naturalmente as tentativas, e o processamento em lotes limita o volume simultâneo. |
| **Adulteração de Payload em Trânsito** | Baixa | Crítico | Exigência obrigatória de TLS (`https://`) e assinatura criptográfica HMAC-SHA256 em todas as mensagens outbound. |

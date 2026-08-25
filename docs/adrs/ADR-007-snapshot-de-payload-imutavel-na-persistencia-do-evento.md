# ADR-007 — Snapshot de Payload Imutável na Persistência do Evento

## Status

Aprovado

## Contexto

Ao inserir um evento na tabela `webhook_outbox` durante a execução de `changeStatus` em `src/modules/orders/order.service.ts`, surge a dúvida arquitetural:
1. Deve-se gravar apenas referências relacionais (`order_id`, `from_status`, `to_status`) e consultar o banco de dados para renderizar o payload JSON no momento do envio pelo worker?
2. Ou deve-se serializar e armazenar um snapshot JSON completo e imutável do payload já no momento da inserção dentro da transação SQL?

Em um ambiente B2B com transições de status rápidas (ex: `PAID` -> `PROCESSING` -> `SHIPPED`), se a outbox armazenar apenas o `order_id` e o worker demorar alguns segundos para despachar, uma consulta dinâmica ao banco de dados no momento do envio poderia ler um estado posterior do pedido (ex: `SHIPPED` com valores ou dados atualizados), gerando payloads incorretos ou contraditórios em relação à transição auditada daquele evento específico.

## Decisão

1. **Snapshot imutável na inserção:** O payload JSON completo do webhook será serializado e gravado no campo `payload` (tipo `Json` no MySQL/Prisma) da tabela `webhook_outbox` no exato momento em que a transição de status é executada dentro de `prisma.$transaction`.
2. **Payload enxuto e estático:** O corpo da mensagem conterá os campos essenciais para o cliente B2B:
   - `event_id`: Identificador único (UUID v4).
   - `event_type`: Identificador de tipo (ex: `order.status_changed`).
   - `timestamp`: Data/hora ISO 8601 da ocorrência da transição.
   - `order_id`: UUID do pedido.
   - `order_number`: Código legível do pedido (ex: `ORD-000001`).
   - `from_status`: Status anterior (ou `null` na criação).
   - `to_status`: Novo status atualizado.
   - `customer_id`: Identificador do cliente dono do pedido.
   - `total_cents`: Valor total do pedido em centavos.
3. **Exclusão de itens detalhados:** Não incluir a lista completa de itens (`order_items`) no payload de notificação para manter o tamanho reduzido (abaixo de 2 KB, muito aquém do teto de 64 KB). Clientes que necessitarem do detalhamento item a item podem consultar a rota existente `GET /api/v1/orders/:id`.

## Alternativas Consideradas

### 1. Renderização dinâmica do payload pelo worker no momento do envio
- **Descrição:** Gravar apenas `order_id` na outbox e deixar para o worker fazer `prisma.order.findUnique` com joins antes de disparar o HTTP call.
- **Motivo do descarte:** Gera condições de corrida (race conditions) graves. Se o pedido sofrer novas mutações antes do processamento do evento anterior, o payload enviado refletirá o estado futuro do pedido, e não o estado no instante da mudança original. Além disso, geraria overhead desnecessário de queries e joins no banco de dados durante o ciclo do worker.

### 2. Payload completo com todas as entidades associadas (Full Graph Payload)
- **Descrição:** Incluir todos os itens do pedido, dados cadastrais completos do cliente, histórico completo e descrições dos produtos no JSON do webhook.
- **Motivo do descarte:** Aumenta o consumo de armazenamento da outbox, eleva a complexidade de serialização e eleva o risco de ultrapassar o limite de 64 KB em pedidos corporativos com centenas de itens.

## Consequências

### Positivas
- **Consistência temporal absoluta (Point-in-time correctness):** O payload entregue reflete com exatidão matemática o estado do pedido no momento exato em que a transição de status foi comitada.
- **Performance otimizada no worker:** O worker não precisa executar queries pesadas de montagem de entidade; basta ler o campo `payload` e despachar a requisição HTTP.
- **Payload previsível e seguro:** Menor consumo de largura de banda e aderência estrita ao limite de tamanho de 64 KB.

### Negativas
- **Leve aumento no tamanho da linha da outbox:** Cada registro armazena a string JSON do payload além dos metadados de controle.

### Trade-offs
- Aceita-se um consumo marginalmente maior de bytes por linha na tabela `webhook_outbox` para garantir determinismo e eliminar por completo race conditions entre o estado do banco e as mensagens enviadas.

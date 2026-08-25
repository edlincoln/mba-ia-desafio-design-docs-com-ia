# ADR-005 — Garantia de Entrega At-Least-Once com Deduplicação via Event ID

## Status

Aprovado

## Contexto

Em arquiteturas distribuídas operando sobre HTTP, falhas parciais de rede são inevitáveis. Uma situação clássica ocorre quando o worker despacha a notificação HTTP, o servidor do cliente recebe e processa o evento com sucesso, mas a resposta `200 OK` é interrompida por uma oscilação na conexão antes de atingir o worker.

Nesse cenário, o worker registrará um timeout ou falha de conexão e agendará uma retentativa (conforme ADR-003), resultando no reenvio do mesmo evento. É imperativo definir formalmente o modelo de consistência e entrega adotado pelo sistema.

## Decisão

1. **Semântica de entrega At-Least-Once:** O sistema garantirá formalmente a entrega de "ao menos uma vez" para todos os eventos de status gerados na plataforma.
2. **Identificador único imutável (`X-Event-Id`):** Cada evento persistido na tabela `webhook_outbox` receberá um UUID v4 no momento de sua criação. Esse identificador será transmitido tanto no corpo do JSON (`event_id`) quanto no cabeçalho HTTP `X-Event-Id`.
3. **Deduplicação delegada ao cliente:** A responsabilidade de garantir idempotência no processamento final do webhook será delegada ao cliente receptor, que deverá utilizar o `event_id` como chave de deduplicação (armazenando identificadores já processados em cache ou banco local).
4. **Documentação e diretrizes de integração:** O portal do desenvolvedor e os contratos da API especificarão explicitamente o comportamento idempotente esperado dos receptores de webhook.

## Alternativas Consideradas

### 1. Garantia Exactly-Once (Exatamente uma vez)
- **Descrição:** Tentar garantir que nenhum evento seja entregue mais de uma vez sob nenhuma circunstância.
- **Motivo do descarte:** Teoricamente inviável em sistemas distribuídos heterogêneos sem a adoção de protocolos pesados de consenso distribuído (como Two-Phase Commit / 2PC ou transações XA entre o OMS e a infraestrutura de cada cliente externo). A complexidade operacional e a latência tornariam o sistema inviável e frágil.

### 2. Garantia At-Most-Once (No máximo uma vez / "Fire-and-forget")
- **Descrição:** O worker tenta enviar o webhook uma única vez; se falhar, descarta o evento imediatamente sem retentativas.
- **Motivo do descarte:** Viola diretamente o objetivo de negócio do projeto, pois qualquer oscilação transitória na internet faria com que os clientes perdessem atualizações críticas de pedidos, forçando-os a retornar ao polling agressivo no endpoint `GET /orders`.

## Consequências

### Positivas
- **Máxima confiabilidade de entrega:** Garante que nenhum evento de mudança de status seja silenciosamente perdido devido a falhas transitórias de infraestrutura.
- **Alinhamento com referências da indústria:** Segue o mesmo modelo estabelecido por plataformas consolidadas de pagamento e mensageria (ex: Stripe, GitHub, Shopify, AWS SNS/EventBridge).
- **Simplicidade do lado publicador:** O worker não precisa manter controle de estado compartilhado com clientes externos para orquestrar confirmações transacionais síncronas.

### Negativas
- **Requisito de implementação para o cliente:** Os clientes B2B precisam manter um controle de idempotência (tabela de eventos recebidos ou cache de `event_id`) para evitar processamento duplicado de regras de negócio internas.

### Trade-offs
- Aceita-se a possibilidade de entregas duplicadas esporádicas em caso de perda de confirmação de rede em troca de uma garantia absoluta de que todas as mudanças de status serão entregues aos clientes.

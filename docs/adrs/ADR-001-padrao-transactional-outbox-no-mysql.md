# ADR-001 — Padrão Transactional Outbox no MySQL

## Status

Aprovado

## Contexto

A plataforma Order Management System (OMS) precisa notificar clientes B2B externos em tempo real sempre que o status de um pedido for alterado. Atualmente, o método `changeStatus` em `src/modules/orders/order.service.ts` executa uma transação de banco de dados (`prisma.$transaction`) que atualiza o registro do pedido (`orders`), insere o histórico na tabela `order_status_history` e realiza o débito ou reposição de estoque em `products`.

Se a notificação HTTP externa fosse disparada de forma síncrona dentro dessa transação ou serviço:
1. A transação do banco permaneceria aberta durante toda a chamada de rede externa, aumentando a contenção de locks e a latência de ponta a ponta do OMS.
2. Caso o endpoint do cliente estivesse fora do ar ou lento, a transição de status do pedido falharia ou sofreria timeout, gerando inconsistência ou impedindo a operação do sistema.
3. Não haveria mecanismo transacional seguro para garantir que a mudança no banco de dados e o envio da notificação ocorressem de maneira atômica ("problema da escrita dupla" / dual-write problem).

## Decisão

Adotar o padrão **Transactional Outbox** utilizando o próprio banco de dados MySQL existente:
1. Criar a tabela `webhook_outbox` no schema do banco (`prisma/schema.prisma`).
2. Durante a execução do método `changeStatus` em `src/modules/orders/order.service.ts`, dentro da mesma transação SQL (`tx`) que altera o pedido e audita o histórico, persistir um registro na tabela `webhook_outbox` com os dados do evento e status `PENDING`.
3. Um processo worker separado e desacoplado será responsável por ler os eventos da outbox e realizar o despacho HTTP de forma assíncrona.
4. Se a transação de negócio sofrer rollback, o evento da outbox é revertido automaticamente, eliminando qualquer risco de inconsistência entre o estado do pedido e as notificações.

## Alternativas Consideradas

### 1. Disparo HTTP síncrono no `OrderService`
- **Descrição:** Realizar a chamada HTTP para os clientes diretamente no fluxo de `changeStatus` logo após ou antes de persistir o pedido.
- **Motivo do descarte:** Viola o princípio de isolamento e resiliência. Qualquer latência ou indisponibilidade do cliente travaria a transação do banco e impactaria o throughput global da API de pedidos. Além disso, se a chamada HTTP tivesse sucesso mas o commit do banco falhasse (ou vice-versa), o estado ficaria irremediavelmente inconsistente.

### 2. Message Broker / Redis Streams / RabbitMQ dedicado
- **Descrição:** Publicar o evento de mudança de status em um cluster de mensageria externo como Redis Streams, RabbitMQ ou Apache Kafka.
- **Motivo do descarte:** Introduziria complexidade operacional excessiva para o time atual (infraestrutura adicional para provisionar, monitorar, gerenciar clusters e failover). Além disso, a publicação em mensageria externa fora da transação MySQL ainda estaria sujeita a falhas de dual-write (ex: o banco commita mas a publicação no broker falha).

### 3. Triggers nativas no MySQL com notificação externa
- **Descrição:** Utilizar triggers no MySQL para detectar alterações na tabela `orders` e notificar o worker.
- **Motivo do descarte:** O MySQL não possui mecanismo nativo de pub/sub assíncrono para processos externos (ao contrário do `LISTEN`/`NOTIFY` do PostgreSQL). Triggers no MySQL só executam SQL e não conseguem notificar processos externos sem mecanismos artificiais e instáveis (como UDFs de rede ou escrita em arquivos do SO).

## Consequências

### Positivas
- **Atomicidade garantida:** A inserção do evento e a mudança de status do pedido ocorrem dentro do mesmo bloco transacional ACID do MySQL.
- **Zero infraestrutura adicional:** Reutiliza o banco MySQL e o pool de conexões Prisma já configurados no projeto.
- **Isolamento de falhas:** Problemas na infraestrutura de rede externa ou indisponibilidade de clientes B2B não afetam a criação ou transição de pedidos na API.

### Negativas
- **Consumo de I/O no banco relacional:** As operações de inserção, leitura e atualização de eventos na outbox geram carga adicional de I/O no MySQL.
- **Necessidade de limpeza/expurgo:** A tabela `webhook_outbox` crescerá continuamente, demandando estratégia futura de arquivamento/expurgo para eventos processados.

### Trade-offs
- Aceita-se uma latência de processamento de poucos segundos (assíncrona) em vez de notificação estritamente imediata, garantindo em troca total confiabilidade, resiliência transacional e simplicidade operacional.

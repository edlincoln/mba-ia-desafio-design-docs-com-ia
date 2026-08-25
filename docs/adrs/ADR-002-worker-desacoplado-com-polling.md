# ADR-002 — Worker em Processo Desacoplado com Polling

## Status

Aprovado

## Contexto

Com a decisão de utilizar o padrão Transactional Outbox (ADR-001), é necessário definir como os eventos inseridos na tabela `webhook_outbox` serão consumidos, processados e despachados para as URLs dos clientes B2B.

Os requisitos de negócio estipulam que o atraso aceitável para entrega de notificações é de até 10 segundos ("tempo real aceitável" para integrações B2B). Além disso, o processamento de background não deve degradar o desempenho da API HTTP nem interromper entregas em andamento caso a API receba deploy ou reinicie.

## Decisão

1. **Processo isolado (Standalone Worker):** Criar um ponto de entrada dedicado em `src/worker.ts`, executado como um processo Node.js independente da API HTTP (`src/server.ts`), com script dedicado `"worker": "tsx watch --env-file=.env src/worker.ts"` (desenvolvimento) e `"start:worker": "node --env-file=.env dist/worker.js"` (produção).
2. **Estratégia de leitura por Polling:** O worker executará um loop contínuo de polling com intervalo fixo de 2 segundos (2000 ms), buscando lotes pequenos (batch) de eventos pendentes ordenados por `createdAt ASC`.
3. **Instância dedicada do PrismaClient:** Como é um processo Node.js separado, o worker instanciará seu próprio `PrismaClient` via `createPrismaClient()` em `src/config/database.ts`, compartilhando as mesmas credenciais e pool de conexões do MySQL.
4. **Execução Single-Worker na fase inicial:** O worker operará em instância única na primeira versão, garantindo ordenação natural por `createdAt` para eventos de um mesmo pedido sem a complexidade de locks distribuídos ou particionamento.

## Alternativas Consideradas

### 1. Execução in-process dentro da API Express (`src/server.ts`)
- **Descrição:** Executar o loop de envio em background dentro da mesma instância do servidor Express.
- **Motivo do descarte:** Alto acoplamento. Um pico de tráfego HTTP competiria por CPU/event-loop com o envio de webhooks. Reinicializações ou deploys da API interromperiam requisições de webhook em voo, aumentando a probabilidade de falhas e reprocessamento desnecessário.

### 2. Change Data Capture (CDC) com Debezium / Kafka Connect
- **Descrição:** Capturar logs binários do MySQL (binlog) e transmitir eventos para um pipeline de streaming em tempo real.
- **Motivo do descarte:** Complexidade operacional e custo desproporcionais para a escala e o tamanho do time atual. Introduziria múltiplos novos componentes de infraestrutura (Zookeeper/Kafka/Debezium) para atender a um requisito de latência de até 10 segundos perfeitamente suprido por polling de 2 segundos.

### 3. Notificação via banco de dados (Triggers / Sockets)
- **Descrição:** Tentar disparar notificações a partir de triggers do MySQL.
- **Motivo do descarte:** Incompatibilidade técnica com MySQL, que não possui mecanismo nativo de notificação assíncrona para consumidores externos.

## Consequências

### Positivas
- **Isolamento operacional:** A API pode ser escalada, reiniciada ou sofrer instabilidades sem interromper ou matar o ciclo de vida do worker de webhooks.
- **Previsibilidade e controle de carga:** O worker consome eventos em batches configuráveis, evitando picos repentinos de chamadas HTTP externas ou esgotamento de conexões com o MySQL.
- **Atendimento de SLA:** O ciclo de polling de 2 segundos cumpre com folga a meta de entrega abaixo de 10 segundos acordada com os clientes.

### Negativas
- **Latência mínima fixa:** O evento aguardará no mínimo entre alguns milissegundos e 2 segundos antes do início do processamento.
- **Gestão de dois processos:** Requer orquestração separada em ambientes de produção (ex: containers ou serviços dedicados para API e Worker).

### Trade-offs
- Opta-se pela simplicidade operacional de um processo único com polling a cada 2s em detrimento de arquiteturas reativas complexas (CDC/Brokers), mantendo a garantia de ordenação por pedido enquanto o worker for single-instance.

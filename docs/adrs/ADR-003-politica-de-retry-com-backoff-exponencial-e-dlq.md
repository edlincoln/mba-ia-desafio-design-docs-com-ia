# ADR-003 — Política de Retry com Backoff Exponencial e Dead Letter Queue (DLQ)

## Status

Aprovado

## Contexto

Endpoints HTTP de clientes B2B estão sujeitos a instabilidades transitórias de rede, falhas temporárias de infraestrutura (erros 5xx), timeouts e janelas programadas de manutenção técnica.

Se o sistema desistir do envio logo na primeira falha, a garantia de entrega da notificação de pedido será violada. Por outro lado, retentativas imediatas ou agressivas podem agravar a sobrecarga no servidor do cliente (efeito "thundering herd"). Além disso, retentativas infinitas manteriam eventos zumbis acumulando indefinidamente na tabela de outbox caso um cliente desative seu endpoint sem aviso prévio.

## Decisão

1. **Limite de 5 tentativas:** O sistema efetuará no máximo 5 tentativas de entrega antes de classificar a falha como permanente.
2. **Progressão de Backoff Exponencial escalonada:** Os intervalos de espera entre as tentativas seguirão a escala:
   - Tentativa 1 (após falha inicial): **1 minuto**
   - Tentativa 2: **5 minutos**
   - Tentativa 3: **30 minutos**
   - Tentativa 4: **2 horas**
   - Tentativa 5: **12 horas**
   - *Tempo total acumulado de resiliência:* aproximadamente **14 horas e 38 minutos**, cobrindo com segurança janelas de manutenção de clientes.
3. **Timeout por tentativa:** Cada requisição HTTP terá timeout estrito de **10 segundos**.
4. **Tabela dedicada de Dead Letter Queue (`webhook_dead_letter`):** Ao esgotar a 5ª tentativa sem sucesso, o evento será removido ou marcado como movido na outbox e persistido na tabela `webhook_dead_letter` com o payload completo, histórico de erros e timestamp de exaustão.
5. **Replay manual administrativo:** Criação de endpoint restrito `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, exigindo permissão de role `ADMIN`, que reinserirá o evento na tabela `webhook_outbox` como pendente e auditará o operador responsável pela ação.

## Alternativas Consideradas

### 1. Política agressiva de 3 tentativas em janela curta (ex: 1m, 5m, 15m)
- **Descrição:** Tentar apenas 3 vezes em no máximo 30 minutos e descartar em seguida.
- **Motivo do descarte:** Cenário insuficiente para clientes reais da plataforma. Históricos anteriores comprovaram que manutenções planejadas de clientes B2B duram frequentemente entre 2 e 4 horas. Três tentativas rápidas moveriam prematuramente eventos válidos para a DLQ.

### 2. Retentativas infinitas com teto de backoff (ex: a cada 24h indefinidamente)
- **Descrição:** O worker retentaria para sempre até receber status 2xx.
- **Motivo do descarte:** Se um cliente remover seu servidor permanentemente, o sistema acumularia registros pendentes eternamente na outbox, degradando as queries de polling e consumindo recursos desnecessários.

### 3. Manter status FAILED na própria tabela `webhook_outbox` sem tabela DLQ separada
- **Descrição:** Apenas alterar o status do registro na outbox para `FAILED`.
- **Motivo do descarte:** Misturar eventos ativos com eventos permanentemente falhos polui os índices da outbox, prejudica a performance das queries periódicas do worker e dificulta a visualização e gestão operacional de auditoria da DLQ.

## Consequências

### Positivas
- **Alta tolerância a falhas:** Cobre interrupções curtas (blips de rede) e longas (janelas de manutenção de até 14+ horas).
- **Proteção do receptor:** O backoff exponencial evita bombardear servidores de clientes que estejam tentando se recuperar de falhas.
- **Isolamento e rastreabilidade:** A tabela `webhook_dead_letter` fornece um histórico claro para auditoria, diagnóstico de causa-raiz e reprocessamento controlado via endpoint administrativo.

### Negativas
- **Complexidade de controle de estado:** Requer o gerenciamento de campos como `attemptCount`, `nextRetryAt` e `lastError` nos registros de outbox.
- **Operação manual para DLQ:** Eventos que atingirem a DLQ dependem de intervenção de um administrador para replay após a correção do endpoint no cliente.

### Trade-offs
- Estabelece-se um limite determinístico de tentativas (5x) e tempo (~15h) para proteger a saúde da fila de outbox, disponibilizando uma DLQ com replay manual para garantir que nenhuma notificação de pedido seja irrevogavelmente perdida.

# ADR-004 — Autenticação HMAC-SHA256 com Segredo Rotacionável por Endpoint

## Status

Aprovado

## Contexto

As notificações de webhooks transmitem dados comerciais sensíveis sobre pedidos (identificadores, status, valores monetários, identificadores de cliente) através da internet pública para servidores externos de clientes B2B.

Sem mecanismos criptográficos adequados:
1. Um atacante intermediário poderia adulterar o payload ou injetar notificações falsas nos servidores dos clientes (spoofing / tampering).
2. O vazamento de uma credencial em um cliente poderia comprometer a segurança de todos os outros clientes caso um segredo global fosse utilizado.
3. A necessidade de atualizar ou revogar uma chave vazada sem suporte à rotação suave causaria quebra imediata na integração do cliente (downtime).

## Decisão

1. **Assinatura digital HMAC-SHA256:** Cada requisição outbound enviada pelo worker será assinada computando o HMAC (Hash-based Message Authentication Code) com algoritmo SHA-256 sobre o corpo bruto (raw JSON body) da requisição.
2. **Segredo exclusivo por endpoint (Unique Secret):** Cada cadastro de webhook endpoint possuirá seu próprio segredo criptográfico gerado pelo OMS (mínimo de 32 bytes hexadecimais aleatórios via `crypto.randomBytes`).
3. **Cabeçalhos de segurança obrigatórios:** O worker transmitirá nos headers da requisição HTTP:
   - `X-Signature`: Assinatura hexadecimal HMAC-SHA256 gerada com a secret ativa.
   - `X-Timestamp`: Timestamp ISO 8601 da geração do envio para proteção do cliente contra ataques de repetição (replay attacks).
   - `X-Event-Id`: Identificador único do evento (UUID).
   - `X-Webhook-Id`: Identificador único do cadastro do webhook receptor.
4. **Mecanismo de rotação com Grace Period de 24h:** O endpoint de rotação (`POST /api/v1/webhooks/:id/rotate-secret`) gerará um novo segredo ativo e manterá o segredo anterior válido na base de dados por uma janela de transição de 24 horas (`previousSecret` e `previousSecretExpiresAt`), permitindo migração de chaves sem indisponibilidade.
5. **TLS obrigatório e limite de payload:** URLs cadastradas devem obrigatoriamente utilizar o protocolo `https://` (validado via Zod). Payloads possuem limite estrito de **64 KB**; qualquer evento excedente será bloqueado com erro.

## Alternativas Consideradas

### 1. Segredo compartilhado global da plataforma
- **Descrição:** Utilizar uma única chave de assinatura para todos os webhooks de todos os clientes.
- **Motivo do descarte:** Risco de segurança inaceitável. Se um único cliente B2B expuser seu segredo em logs públicos ou sofrer vazamento, a autenticidade de toda a plataforma de notificações estaria comprometida.

### 2. Autenticação mTLS (Mutual TLS)
- **Descrição:** Exigir certificados digitais X.509 de cliente e servidor para cada conexão.
- **Motivo do descarte:** Complexidade de integração e fricção operacional elevadas para os times de TI dos clientes B2B. A gestão de expiração e renovação de certificados de clientes aumentaria exponencialmente os chamados de suporte.

### 3. Criptografia asimétrica com par de chaves pública/privada (RSA/ECDSA)
- **Descrição:** Assinar requisições com chave privada do OMS e disponibilizar chave pública para os clientes.
- **Motivo do descarte:** Desnecessário para comunicação outbound pontual e mais custoso computacionalmente. O padrão universal de mercado (adotado por Stripe, GitHub e Shopify) é HMAC-SHA256 com chave simétrica por endpoint.

## Consequências

### Positivas
- **Padrão de mercado amplamente suportado:** Clientes B2B encontram bibliotecas nativas de HMAC-SHA256 em praticamente todas as linguagens (Node, Java, Python, C#, PHP, Go).
- **Isolamento total de segurança:** Um incidente de segurança em um cliente não afeta nenhuma outra integração.
- **Transição suave sem indisponibilidade:** A janela de 24h de grace period permite que clientes atualizem suas variáveis de ambiente sem perda de pacotes.

### Negativas
- **Responsabilidade do cliente:** O cliente precisa implementar o cálculo do hash e a validação do cabeçalho `X-Signature` em seu receptor.
- **Gestão de estado de chaves:** O modelo de dados precisa armazenar o histórico de rotação (`currentSecret`, `previousSecret`, `previousSecretExpiresAt`).

### Trade-offs
- A exigência de HMAC-SHA256 impõe um pequeno esforço de implementação nos clientes receptores em troca de garantias sólidas de autenticidade, integridade e não-repúdio na entrega de notificações.

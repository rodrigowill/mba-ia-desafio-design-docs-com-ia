# ADR-004: Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação de 24h

## Status

Aceito

- **Data:** Reunião técnica de quinta-feira (ver `TRANSCRICAO.md`)
- **Decisores:** Sofia (Segurança), Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Origem:** `TRANSCRICAO.md` (`[09:19]`–`[09:23]`, `[09:44]`–`[09:47]`) e código existente (`src/shared/logger/index.ts`)

## Contexto

Os webhooks de notificação enviam dados de pedidos (`order_id`, `order_number`, status, `customer_id`, `total_cents`) para endpoints externos fora da infraestrutura da empresa (`[09:19] Sofia`, `[09:43] Diego`). O cliente receptor precisa conseguir comprovar criptograficamente que a requisição foi originada pelo OMS e que o corpo não foi adulterado em trânsito. Além disso, existe histórico real de cliente que vazou secret em logs de aplicação (`[09:22] Diego`).

## Decisão

1. **Assinatura HMAC-SHA256:** assinar o corpo da requisição utilizando o algoritmo **HMAC-SHA256** e enviar o resultado no header **`X-Signature`** (`[09:20] Sofia`, `[09:22] Sofia`, `[09:44] Diego`).
2. **Secret única por endpoint:** cada cadastro de webhook possui uma secret exclusiva, gerada pelo sistema e devolvida na criação (`[09:21] Sofia`, `[09:31] Marcos`). Não haverá secret global da plataforma.
3. **Rotação com *grace period* de 24 horas:** disponibilizar endpoint para o cliente solicitar uma nova secret; durante **24 horas**, a secret antiga permanece válida em paralelo à nova para permitir migração sem downtime (`[09:21] Sofia`, `[09:22] Sofia`). Após 24h, a secret antiga expira.
4. **Higiene complementar de segurança:**
   - URLs de destino exigem **HTTPS (TLS obrigatório)** via validação Zod (`[09:23] Sofia`).
   - Envio do header `X-Timestamp` para apoiar proteção contra *replay attack* do lado do cliente (`[09:44] Diego`).
   - Inclusão dos campos sensíveis de secret nos `redactPaths` do logger Pino (`src/shared/logger/index.ts`) para evitar vazamento em logs da própria plataforma.
   - Revisão obrigatória de segurança pela Sofia (mínimo de 2 dias úteis antes do deploy) cobrindo geração de secret e cálculo do HMAC (`[09:46] Sofia`).

## Alternativas Consideradas

### 1. Secret global compartilhada pela plataforma
- **Prós:** Mais simples de armazenar e configurar (uma única variável de ambiente).
- **Contras:** Se qualquer cliente vazar a secret (cenário já ocorrido), a segurança de **todos** os clientes fica comprometida simultaneamente, e uma rotação impactaria toda a base.
- **Motivo do descarte:** Raio de impacto inaceitável (`[09:21] Sofia`, `[09:22] Diego`).

### 2. Rotação imediata (sem *grace period*)
- **Prós:** Revoga a secret antiga instantaneamente.
- **Contras:** Causa falha imediata nas entregas enquanto o cliente não atualiza o serviço receptor em produção.
- **Motivo do descarte:** Necessidade de transição sem indisponibilidade (`[09:21] Sofia`).

## Consequências

### Positivas
- **Autenticidade e integridade:** clientes validam origem e ausência de adulteração com bibliotecas padrão de HMAC-SHA256 (`[09:20] Sofia`).
- **Contenção de vazamentos:** comprometimento de uma secret afeta apenas um endpoint específico.
- **Rotação sem downtime:** o período de graça de 24h permite migração segura do lado do cliente.

### Negativas
- **Complexidade adicional no schema e envio:** o modelo de configuração precisa suportar secret ativa e secret anterior com expiração durante a janela de 24h, e a assinatura durante a rotação requer atenção (a validação com revisão de segurança da Sofia cobre esse ponto).
- **Cuidados extras de armazenamento e logs:** secrets não podem vazar em logs, respostas de listagem comuns ou erros.

### Trade-off explícito
Aceitamos maior complexidade na gestão e rotação de secrets por endpoint (além do prazo de 2 dias úteis de revisão de segurança) em troca de **isolamento do raio de vazamento** e **rotação operacionalmente segura**.

## Referências

- `TRANSCRICAO.md`: `[09:19]–[09:23]`, `[09:31]`, `[09:44]–[09:47]`
- `src/shared/logger/index.ts`: configuração `redactPaths` do Pino
- [ADR-005: Entrega At-Least-Once com X-Event-Id](ADR-005-entrega-at-least-once-com-event-id.md)

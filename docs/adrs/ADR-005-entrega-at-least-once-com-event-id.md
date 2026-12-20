# ADR-005: Entrega At-Least-Once com Deduplicação via X-Event-Id

## Status

Aceito

- **Data:** Reunião técnica de quinta-feira (ver `TRANSCRICAO.md`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Sofia (Segurança), Marcos (PM)
- **Origem:** `TRANSCRICAO.md` (`[09:24]`–`[09:26]`, `[09:44]`)

## Contexto

Em entregas HTTP distribuídas com polling e retries ([ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-003](ADR-003-politica-de-retry-backoff-e-dlq.md)), falhas de rede após o servidor do cliente processar a requisição (como timeout de leitura após 10s ou queda de conexão antes do ACK HTTP) ou replays manuais da DLQ podem ocasionar o reenvio de um mesmo evento. É necessário definir a semântica de entrega do contrato de webhooks e deixar claro o papel de cada lado.

## Decisão

1. Adotar a garantia de entrega ***at-least-once*** (pelo menos uma vez): o OMS garante que tentará entregar o evento até confirmação ou envio à DLQ, mas **não impede entregas duplicadas** (`[09:24] Diego`, `[09:26] Larissa`).
2. Gerar um **`event_id` único (UUID)** no momento em que o evento é inserido na `webhook_outbox` (`[09:25] Diego`).
3. Enviar esse identificador tanto no header HTTP **`X-Event-Id`** quanto no corpo JSON do payload (`event_id`) (`[09:25] Diego`, `[09:43] Diego`, `[09:44] Diego`).
4. A **deduplicação/idempotência** é responsabilidade do cliente receptor utilizando o `X-Event-Id`, devendo isso ser destacado na documentação do portal de desenvolvedor (`[09:25] Diego`, `[09:26] Marcos`).

## Alternativas Consideradas

### 1. Garantia *exactly-once* (exatamente uma vez)
- **Prós:** Elimina a necessidade de lógica de deduplicação nos clientes.
- **Contras:** Exige protocolos de coordenação bidirecional ou transações distribuídas entre o OMS e cada cliente externo, aumentando drasticamente a complexidade e fragilidade da integração HTTP.
- **Motivo do descarte:** Desproporcionalmente complexo para webhooks HTTP; *at-least-once* com `event_id` é o padrão de mercado (citado como prática adotada por Stripe e GitHub em `[09:25] Diego`).

## Consequências

### Positivas
- **Simplicidade e confiabilidade no emissor:** o worker não precisa de coordenação distribuída complexa para tentar reenviar eventos duvidosos.
- **Alinhamento com padrões de mercado:** integradores habituados a Stripe/GitHub já implementam idempotência baseada em `event_id` (`[09:25] Diego`).
- **Rastreabilidade ponta a ponta:** o mesmo `event_id` acompanha o evento desde a outbox, passando pelos logs/histórico de entregas, retries e DLQ.

### Negativas
- **Responsabilidade transferida ao cliente:** se o cliente não persistir/verificar `X-Event-Id`, pode processar a mesma transição de pedido mais de uma vez (`[09:25] Sofia`).
- **Necessidade de documentação clara:** exige esforço de produto/PM para comunicar a regra de idempotência no portal de desenvolvedor (`[09:26] Marcos`).

### Trade-off explícito
Aceitamos transferir a responsabilidade de deduplicação para o consumidor (e o risco de processamento duplicado caso ele não a implemente) em troca de **simplicidade arquitetural**, **resiliência via retry seguro** e **aderência ao padrão de mercado**.

## Referências

- `TRANSCRICAO.md`: `[09:24]–[09:26]`, `[09:43]–[09:44]`
- [ADR-002: Worker em Processo Separado com Polling de 2 Segundos](ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e DLQ em Tabela Separada](ADR-003-politica-de-retry-backoff-e-dlq.md)

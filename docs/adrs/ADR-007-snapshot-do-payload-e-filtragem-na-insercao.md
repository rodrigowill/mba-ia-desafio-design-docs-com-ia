# ADR-007: Snapshot do Payload na Inserção e Filtragem por Status na Outbox

## Status

Aceito

- **Data:** Reunião técnica de quinta-feira (ver `TRANSCRICAO.md`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM)
- **Origem:** `TRANSCRICAO.md` (`[09:23]`–`[09:24]`, `[09:33]`–`[09:34]`, `[09:43]`–`[09:44]`, `[09:51]`–`[09:52]`)

## Contexto

Ao registrar um evento de mudança de status na `webhook_outbox`, duas escolhas de modelagem afetam consistência temporal, volume de dados no MySQL e tamanho do tráfego HTTP:
1. Onde aplicar o filtro de quais status cada webhook deseja receber (`PAID`, `SHIPPED`, `DELIVERED`, etc.).
2. Se a outbox deve armazenar apenas o `order_id` (montando o payload na hora do envio pelo worker) ou já gravar o snapshot JSON renderizado no momento da transição.

## Decisão

1. **Snapshot renderizado na inserção:** a tabela `webhook_outbox` armazena o **payload JSON já renderizado** no momento da mudança de status dentro da transação (`[09:52] Larissa`, `[09:52] Diego`, `[09:52] Bruno`).
2. **Payload enxuto (sem `items`):** o JSON contém apenas `event_id`, `event_type` (`"order.status_changed"`), `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos como `total_cents`. Itens do pedido ficam fora do payload; caso precise de detalhes, o cliente consulta `GET /api/v1/orders/:id` (citado na reunião como `GET /orders/:id`) (`[09:43] Diego`, `[09:44] Bruno`).
3. **Filtragem na inserção:** a checagem da lista de status assinados pelos webhooks ativos do cliente ocorre **antes de inserir na outbox**. Se nenhum webhook ativo do cliente assina aquele `to_status`, nenhuma linha é gravada (`[09:33] Marcos`, `[09:34] Bruno`, `[09:34] Diego`).
4. **Limite de payload:** caso um payload exceda **64KB**, o sistema retorna erro em vez de truncar os dados (`[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa`).

## Alternativas Consideradas

### 1. Guardar apenas `order_id` na outbox e montar o payload no momento do envio
- **Prós:** Menor espaço ocupado por linha na tabela `webhook_outbox`.
- **Contras:** Se o pedido sofrer alterações entre o commit e o disparo (ou durante retries/replay horas depois), o evento entregue refletirá o estado atual do pedido, e não o estado exato de quando a transição ocorreu. Além disso, gera queries extras de leitura pelo worker.
- **Motivo do descarte:** Perda de fidelidade histórica do evento (`[09:52] Larissa`, `[09:52] Diego`).

### 2. Inserir todos os eventos na outbox e filtrar apenas na hora do envio pelo worker
- **Prós:** Lógica de publicação ainda mais simples dentro da transação.
- **Contras:** Gera linhas desnecessárias na `webhook_outbox` e trabalho desperdiçado no polling para clientes que só querem ouvir um subconjunto de status (ex.: `SHIPPED` e `DELIVERED`).
- **Motivo do descarte:** Economia de armazenamento e redução de ruído no worker (`[09:34] Bruno`, `[09:34] Diego`).

### 3. Incluir a lista completa de `items` no payload do webhook
- **Prós:** Evita chamada adicional do cliente para `GET /api/v1/orders/:id`.
- **Contras:** Infla o tamanho de todas as linhas da outbox, da DLQ e dos requests HTTP, aumentando risco de atingir o teto de 64KB em pedidos grandes.
- **Motivo do descarte:** Manter o payload enxuto e estável (`[09:43] Diego`, `[09:44] Bruno`).

## Consequências

### Positivas
- **Fidelidade temporal:** retries e replays da DLQ entregam exatamente a foto do pedido no instante em que o status mudou.
- **Menos carga na outbox e no worker:** apenas eventos efetivamente assinados ocupam espaço e são processados.
- **Payload previsível e leve:** manter `items` fora do JSON mantém o tamanho bem abaixo do limite de 64KB.

### Negativas
- **Maior uso de disco por evento salvo:** o JSON completo é persistido na `webhook_outbox` (e eventualmente copiado para `webhook_dead_letter`).
- **Consulta extra na transação de `changeStatus`:** `publishWebhookEvent` precisa verificar as configurações de webhook ativas do `customerId` dentro da transação antes de inserir.
- **Chamada adicional pelo cliente quando precisa de itens:** integradores que precisarem dos SKUs/quantidades precisam consultar `GET /api/v1/orders/:id`.

### Trade-off explícito
Aceitamos armazenar o payload JSON renderizado (e fazer uma consulta de assinaturas dentro da transação) em troca de **consistência histórica imutável dos eventos** e **menor volume de lixo na outbox**.

## Referências

- `TRANSCRICAO.md`: `[09:23]–[09:24]`, `[09:33]–[09:34]`, `[09:43]–[09:44]`, `[09:51]–[09:52]`
- `src/modules/orders/order.service.ts`: método `changeStatus` (retorna `order` com `orderNumber`, `status`, `customerId`, `totalCents`)
- [ADR-001: Padrão Outbox no MySQL](ADR-001-padrao-outbox-no-mysql.md)
- [ADR-006: Reuso dos Padrões Existentes do Projeto](ADR-006-reuso-dos-padroes-existentes-do-projeto.md)

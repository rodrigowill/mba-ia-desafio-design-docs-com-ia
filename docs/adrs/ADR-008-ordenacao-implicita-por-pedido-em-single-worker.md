# ADR-008: Ordenação Implícita por Pedido em Topologia Single-Worker

## Status

Aceito

- **Data:** Reunião técnica de quinta-feira (ver `TRANSCRICAO.md`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM)
- **Origem:** `TRANSCRICAO.md` (`[09:12]`–`[09:14]`)

## Contexto

Um mesmo pedido pode passar rapidamente por múltiplos estados válidos na máquina de estados de `src/modules/orders/order.status.ts` (por exemplo: `PAID` → `PROCESSING` → `SHIPPED`). Surgiu a dúvida sobre se o sistema deve garantir entrega estritamente ordenada — globalmente ou por pedido — mesmo diante de futura escalabilidade horizontal de workers (`[09:12] Larissa`).

O PM confirmou que nenhum dos clientes B2B solicitou garantia de ordenação global entre pedidos diferentes; a necessidade é acompanhar corretamente as transições de cada pedido (`[09:14] Marcos`).

## Decisão

1. Operar inicialmente em topologia **single-worker** (apenas uma instância de `src/worker.ts` consumindo a `webhook_outbox`).
2. O worker processará os eventos ordenados por **`created_at`** da outbox, proporcionando **ordenação implícita por `order_id`** enquanto houver apenas um worker ativo (`[09:12] Diego`).
3. **Registrar explicitamente como limitação conhecida** que **não há garantia de ordenação global** e que, ao escalar para múltiplos workers em paralelo no futuro, a garantia implícita deixa de valer até que uma estratégia de particionamento ou locking seja adotada (`[09:12] Diego`, `[09:13] Larissa`).

## Alternativas Consideradas

### 1. Particionamento por `order_id` para múltiplos workers desde a v1
- **Prós:** Permite escalabilidade horizontal mantendo ordenação por pedido desde o primeiro dia.
- **Contras:** Adiciona complexidade de coordenação, atribuição de partições e gerenciamento de estado distribuído antes mesmo de haver demanda de vazão que justifique múltiplos workers.
- **Motivo do descarte:** Adiado como problema futuro (`[09:13] Diego`).

### 2. Lock pessimista / fila ordenada por `order_id` entre múltiplos workers
- **Prós:** Permite rodar múltiplas instâncias sem perder ordem por pedido.
- **Contras:** Maior contenção de locks no MySQL e maior complexidade de implementação no polling.
- **Motivo do descarte:** Não necessário para o volume atual; mantido como opção futura (`[09:13] Diego`).

## Consequências

### Positivas
- **Simplicidade na v1:** elimina necessidade de coordenação distribuída, particionamento ou locks complexos no worker.
- **Atende à necessidade real:** clientes recebem transições na ordem esperada por `order_id` no cenário normal (sem retries fora de ordem).

### Negativas
- **Teto de vazão vertical:** uma única instância de worker limita a capacidade máxima de envios simultâneos.
- **Possível inversão em cenários de falha/retry ou futura escala:** se um evento antigo falhar e entrar em backoff enquanto um evento posterior do mesmo pedido é entregue, o cliente pode receber fora de ordem; e escalar horizontalmente exigirá nova decisão arquitetural.
- **Dependência de disciplina do cliente:** integradores não devem depender de ordenação global absoluta entre eventos.

### Trade-off explícito
Aceitamos o limite de rodar apenas um worker (e a ausência de garantia formal de ordenação global) em troca de **entregar a v1 no prazo de 3 sprints** sem antecipar complexidade de processamento distribuído.

## Referências

- `TRANSCRICAO.md`: `[09:12]–[09:14]`
- `src/modules/orders/order.status.ts`: transições sequenciais da máquina de estados
- [ADR-002: Worker em Processo Separado com Polling de 2 Segundos](ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e DLQ em Tabela Separada](ADR-003-politica-de-retry-backoff-e-dlq.md)

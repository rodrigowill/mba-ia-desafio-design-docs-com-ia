# ADR-001: Padrão Outbox no MySQL para Publicação de Eventos de Pedido

## Status

Aceito

- **Data:** Reunião técnica de quinta-feira (ver `TRANSCRICAO.md`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM), Sofia (Segurança)
- **Origem:** `TRANSCRICAO.md` (`[09:03]`–`[09:08]`, `[09:40]`–`[09:41]`, `[09:51]`) e código existente (`src/modules/orders/order.service.ts`, `prisma/schema.prisma`)

## Contexto

O Order Management System (OMS) precisa notificar clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) quando o status de um pedido muda (`[09:00] Marcos`). Atualmente, o método `changeStatus` em `src/modules/orders/order.service.ts` executa uma transação Prisma (`this.prisma.$transaction`) que valida a transição via `canTransition` (`src/modules/orders/order.status.ts`), debita ou repõe estoque (`stockQuantity`), atualiza a tabela `orders` e insere um registro em `order_status_history`.

A aplicação não possui mensageria externa, eventos nem filas. Disparar chamadas HTTP diretamente dentro da transação de mudança de status acoplaria a disponibilidade do OMS à disponibilidade e latência dos endpoints de clientes externos, gerando risco de travamento de transações e impossibilidade de manter consistência via rollback em caso de falha de rede (`[09:04] Bruno`).

## Decisão

Adotar o **padrão Transactional Outbox** utilizando o banco **MySQL** já existente na aplicação (via Prisma):

1. Criar uma tabela `webhook_outbox` no MySQL com identificador **UUID** (`@db.Char(36)`), seguindo a convenção de todas as entidades de negócio em `prisma/schema.prisma` (`[09:51] Larissa`).
2. Na mesma transação Prisma de `changeStatus` em `src/modules/orders/order.service.ts`, registrar o evento na `webhook_outbox`. Se a inserção na outbox falhar, toda a transação sofre rollback (`[09:40] Bruno`, `[09:41] Diego`).
3. Criar índices nos campos de `status` (`pendente`, `processando`, `falhou`, `entregue`) e `created_at` para otimizar a leitura em lote pelo worker (`[09:08] Diego`).
4. O consumo da tabela será feito por um worker assíncrono em processo separado (ver [ADR-002](ADR-002-worker-separado-em-polling.md)).

## Alternativas Consideradas

### 1. Disparo HTTP síncrono dentro de `OrderService.changeStatus`
- **Prós:** Sem nova tabela nem processo adicional; entrega imediata se o cliente responder rápido.
- **Contras:** A transação de mudança de status já é pesada (atualiza `orders`, insere `order_status_history` e altera `products.stockQuantity`). Um cliente lento travaria mudanças de status de outros pedidos, e um cliente fora do ar inviabilizaria decidir entre perder o evento ou fazer rollback do pedido.
- **Motivo do descarte:** Descartado por unanimidade (`[09:04] Bruno`, `[09:04] Larissa`, `[09:06] Diego`).

### 2. Redis Streams (ou broker de fila dedicado)
- **Prós:** Infraestrutura especializada em streaming/filas, desacopla carga de leitura/escrita do MySQL.
- **Contras:** Exige provisionar, operar e monitorar nova infraestrutura (ex.: Redis Cluster), aumentando complexidade operacional para um time pequeno, além de não oferecer atomicidade nativa com a transação MySQL sem implementar outbox de qualquer forma.
- **Motivo do descarte:** Considerado *overengineering* para o tamanho atual do time e volume (`[09:07] Larissa`, `[09:07] Diego`).

## Consequências

### Positivas
- **Atomicidade forte:** se o status do pedido foi commitado, o evento está garantidamente gravado na `webhook_outbox`; se ocorreu rollback, nenhum evento é publicado (`[09:06] Diego`).
- **Zero nova infraestrutura:** reutiliza o MySQL e o Prisma já configurados em `src/config/database.ts`.
- **Isolamento de falhas:** lentidão ou indisponibilidade de clientes externos não bloqueia o fluxo de pedidos.

### Negativas
- **Aumento de carga no MySQL:** escrita adicional por mudança de status elegível e leituras periódicas de polling na tabela `webhook_outbox`.
- **Crescimento contínuo da tabela:** linhas entregues se acumulam até que exista uma rotina de arquivamento/expurgo (ex.: após 30 dias), explicitamente deixada fora de escopo desta fase (`[09:08] Diego`).
- **Consistência eventual:** a notificação não é enviada no mesmo instante do commit, dependendo do ciclo do worker.

### Trade-off explícito
Aceitamos um leve overhead de escrita/leitura no MySQL e a necessidade futura de arquivamento em troca de **garantia transacional** e **simplicidade operacional** sem introduzir um broker externo.

## Referências

- `TRANSCRICAO.md`: `[09:03]–[09:08]`, `[09:40]–[09:41]`, `[09:51]`
- `src/modules/orders/order.service.ts`: método `changeStatus` (`this.prisma.$transaction`)
- `src/modules/orders/order.status.ts`: `canTransition`, `shouldDebitStock`, `shouldReplenishStock`
- `prisma/schema.prisma`: modelos `Order`, `OrderStatusHistory`, `Product` e padrão `@id @default(uuid()) @db.Char(36)`
- [ADR-002: Worker em Processo Separado com Polling de 2 Segundos](ADR-002-worker-separado-em-polling.md)
- [ADR-006: Reuso dos Padrões Existentes do Projeto](ADR-006-reuso-dos-padroes-existentes-do-projeto.md)

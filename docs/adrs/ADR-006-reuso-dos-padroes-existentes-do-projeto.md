# ADR-006: Reuso dos Padrões Existentes do Projeto no Módulo de Webhooks

## Status

Aceito

- **Data:** Reunião técnica de quinta-feira (ver `TRANSCRICAO.md`)
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança)
- **Origem:** `TRANSCRICAO.md` (`[09:27]`–`[09:30]`, `[09:36]`, `[09:41]`, `[09:51]`) e múltiplos módulos reais do repositório

## Contexto

O OMS já possui uma arquitetura modular e convenções bem estabelecidas em Node.js + TypeScript + Express + Prisma. Introduzir novos frameworks, formatos de erro, loggers ou acoplamentos desnecessários entre módulos aumentaria o custo cognitivo e de manutenção para um time pequeno.

## Decisão

Maximizar o reuso dos padrões e componentes já existentes no repositório para a feature de webhooks:

1. **Estrutura modular:** criar o módulo `src/modules/webhooks/` seguindo o padrão de `orders`, `customers`, `products` e `users` (`controller`, `service`, `repository`, `routes`, `schemas`) (`[09:27] Bruno`), registrado em `src/routes/index.ts` e instanciado em `src/app.ts`.
2. **Erros e códigos:** estender `AppError` (`src/shared/errors/app-error.ts`) seguindo o padrão de `InvalidStatusTransitionError` e `InsufficientStockError` (`src/shared/errors/http-errors.ts`), adotando o prefixo **`WEBHOOK_`** para todos os códigos de erro do módulo (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) (`[09:28] Bruno`, `[09:29] Larissa`).
3. **Middleware de erro e validação:** reutilizar `errorMiddleware` (`src/middlewares/error.middleware.ts`), que já trata `AppError`, `ZodError` e erros conhecidos do Prisma (`P2002`, `P2025`), e o middleware `validate` (`src/middlewares/validate.middleware.ts`) com schemas **Zod** (`[09:29] Bruno`).
4. **Autenticação e autorização:** reutilizar `authenticate` e `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`) (`[09:36] Larissa`).
5. **Logger:** reutilizar o **Pino** configurado em `src/shared/logger/index.ts`, sem adicionar nova biblioteca de logs (`[09:29] Bruno`).
6. **Paginação:** reutilizar o helper `paginated` (`src/shared/http/response.ts`) nos endpoints de listagem.
7. **Integração desacoplada com `OrderService`:** criar uma função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o `Prisma.TransactionClient` (`TxClient` já definido em `src/modules/orders/order.service.ts`), evitando injetar o repositório completo de webhooks no `OrderService` (`[09:41] Bruno`, `[09:41] Diego`).
8. **Chaves primárias UUID:** utilizar UUID (`@db.Char(36)`) em todas as novas tabelas, seguindo o padrão de `prisma/schema.prisma` (`[09:51] Larissa`).

## Alternativas Consideradas

### 1. Injetar `WebhookRepository` diretamente no `OrderService`
- **Prós:** Reuso direto de métodos da classe de repositório.
- **Contras:** Cria acoplamento direto e amplo do módulo de pedidos com toda a interface de persistência de webhooks (CRUD, deliveries, DLQ), dificultando testes unitários e manutenção.
- **Motivo do descarte:** A função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` expõe apenas o contrato mínimo necessário dentro da transação (`[09:41] Bruno`, `[09:41] Diego`).

### 2. Adotar IDs auto-incrementais nas novas tabelas de webhook
- **Prós:** Índices ligeiramente menores em MySQL e ordenação natural por ID.
- **Contras:** Quebra a consistência com o restante do schema (`User`, `Customer`, `Product`, `Order`, `OrderItem`, `OrderStatusHistory` usam UUID), além de expor contagem sequencial de eventos externamente.
- **Motivo do descarte:** Padronização com o restante do projeto (`[09:51] Larissa`).

## Consequências

### Positivas
- **Curva de aprendizado mínima:** qualquer engenheiro do time reconhece imediatamente a estrutura de `src/modules/webhooks/`.
- **Zero novas dependências pesadas:** sem novos loggers, frameworks de validação ou camadas de tratamento de erro.
- **Baixo acoplamento:** `OrderService` conhece apenas a função `publishWebhookEvent` e mantém o controle transacional intacto.

### Negativas
- **Restrição às escolhas existentes:** limitações atuais (ex.: formato de erro, estrutura de logger, Express 4) são herdadas pelo novo módulo.
- **Evolução de `redactPaths`:** exige incluir caminhos de secret do módulo de webhooks na configuração existente de `src/shared/logger/index.ts`.

### Trade-off explícito
Aceitamos herdar as convenções e eventuais limites da arquitetura atual (em vez de otimizações isoladas como IDs inteiros ou novas libs) em troca de **consistência de código**, **velocidade de entrega nas 3 sprints** e **facilidade de manutenção**.

## Referências

- `TRANSCRICAO.md`: `[09:27]–[09:30]`, `[09:36]`, `[09:41]`, `[09:51]`
- `src/modules/orders/order.service.ts` (`TxClient`, `changeStatus`)
- `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`
- `src/middlewares/error.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/middlewares/auth.middleware.ts`
- `src/shared/logger/index.ts`
- `src/shared/http/response.ts`
- `src/routes/index.ts` e `src/app.ts`
- `prisma/schema.prisma`

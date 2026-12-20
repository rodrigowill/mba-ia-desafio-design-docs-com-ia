# Tracker de Rastreabilidade

Este documento mapeia os itens identificáveis registrados em `docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md` e `docs/adrs/ADR-001` a `ADR-008` até sua origem verificável na transcrição da reunião técnica (`TRANSCRICAO.md`) ou no código-fonte existente do repositório.

> **Convenções:**
> - **Fonte = `TRANSCRICAO`**: indica requisito, decisão, restrição, alternativa descartada, questão em aberto, risco ou prazo originado na reunião, referenciado no formato `[hh:mm] Nome`.
> - **Fonte = `CODIGO`**: indica componente, padrão arquitetural, tabela, middleware, erro ou dependência pré-existente no repositório, referenciado pelo caminho exato do arquivo.
> - **Resumo de cobertura** (verificado sobre a tabela abaixo): **140 itens** rastreados — **116** com `Fonte = TRANSCRICAO` (**82,9%**) e **24** com `Fonte = CODIGO` (**17,1%**), cobrindo todos os documentos do pacote.

## Matriz de Rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Contexto | Demanda formal de 3 clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) e risco de churn da Atlas até fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | docs/PRD.md | Contexto | Ciclo de vida do pedido (`PENDING` → `PAID` → `PROCESSING` → `SHIPPED` → `DELIVERED` / `CANCELLED`) sem mecanismo de notificação externa | CODIGO | src/modules/orders/order.status.ts |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Latência de entrega percebida como "tempo real": abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Entrega da feature em 3 sprints (incluindo revisão de segurança) para atender prazo de fim de novembro | TRANSCRICAO | [09:46] Larissa |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Eliminar polling contínuo de `GET /orders` pelos 3 clientes B2B integrados | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Janela de retry de quase 15h (`1m`, `5m`, `30m`, `2h`, `12h`) cobrindo manutenções planejadas de ~2h | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-05 | docs/PRD.md | Objetivo | Histórico consultável das últimas 100 entregas por webhook com status, payload, resposta e tempo de resposta | TRANSCRICAO | [09:34] Marcos |
| PRD-OBJ-06 | docs/PRD.md | Objetivo | Rotação de secret com *grace period* de 24 horas antes da invalidação da secret anterior | TRANSCRICAO | [09:21] Sofia |
| PRD-OOS-01 | docs/PRD.md | Fora de Escopo | Webhooks *inbound* (clientes enviando eventos ao OMS) excluídos do escopo | TRANSCRICAO | [09:02] Marcos |
| PRD-OOS-02 | docs/PRD.md | Fora de Escopo | Notificação por e-mail após falhas consecutivas (ex.: 3 falhas) adiada para fase futura | TRANSCRICAO | [09:37] Larissa |
| PRD-OOS-03 | docs/PRD.md | Fora de Escopo | Dashboard visual / painel frontend para clientes fora do escopo (projeto separado) | TRANSCRICAO | [09:40] Larissa |
| PRD-OOS-04 | docs/PRD.md | Fora de Escopo | Arquivamento automático de eventos entregues na outbox (ex.: após 30 dias) fora de escopo | TRANSCRICAO | [09:08] Diego |
| PRD-OOS-05 | docs/PRD.md | Fora de Escopo | Rate limiting de saída por cliente adiado ("observar e decidir depois") | TRANSCRICAO | [09:39] Diego |
| PRD-OOS-06 | docs/PRD.md | Fora de Escopo | Ordenação global e múltiplos workers em paralelo fora de escopo na v1 | TRANSCRICAO | [09:13] Larissa |
| PRD-OOS-07 | docs/PRD.md | Fora de Escopo | Endurecimento de RBAC para CRUD de configuração de webhooks adiado | TRANSCRICAO | [09:37] Sofia |
| PRD-OOS-08 | docs/PRD.md | Fora de Escopo | Envio da lista de `items` do pedido no payload excluído para manter JSON enxuto | TRANSCRICAO | [09:43] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook (`POST`) com `url`, estado ativo e lista de status; gerar secret única automaticamente | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Aceitar `customer_id` explicitamente no body/path (não inferir do JWT do usuário operador) | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Permitir listar (`GET`), editar (`PATCH`) e remover (`DELETE`) webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Filtrar eventos por lista de `OrderStatus` assinados na inserção da outbox | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Gravar evento na `webhook_outbox` na mesma transação de `OrderService.changeStatus` com rollback atômico | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Salvar snapshot imutável e enxuto do payload na inserção (`event_id`, `event_type`, `timestamp`, pedido, sem `items`) | TRANSCRICAO | [09:52] Larissa |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Enviar headers `Content-Type`, `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id` | TRANSCRICAO | [09:44] Diego |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Permitir rotação de secret via API mantendo a anterior válida por 24 horas | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Expor `GET /webhooks/:id/deliveries` com até as últimas 100 entregas (status, payload, resposta, tempo) | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Executar 5 retries (`1m`, `5m`, `30m`, `2h`, `12h`) e mover falha permanente para `webhook_dead_letter` | TRANSCRICAO | [09:17] Diego |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Expor `POST /admin/webhooks/dead-letter/:id/replay` para reenfileirar evento da DLQ como pendente | TRANSCRICAO | [09:18] Diego |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Exigir role `ADMIN` no replay da DLQ com log de auditoria e liberar CRUD a qualquer usuário autenticado na v1 | TRANSCRICAO | [09:36] Sofia |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência inferior a 10 segundos com polling do worker a cada 2 segundos | TRANSCRICAO | [09:10] Larissa |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Timeout HTTP de 10 segundos por chamada outbound do worker | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Entrega *at-least-once* com UUID `X-Event-Id` para deduplicação pelo cliente | TRANSCRICAO | [09:25] Diego |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Consistência transacional entre pedido, histórico, estoque e inserção na outbox | TRANSCRICAO | [09:06] Diego |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | TLS obrigatório (`https://`); rejeitar URLs `http://` na validação | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Assinatura `HMAC-SHA256` sobre o corpo com secret única por endpoint | TRANSCRICAO | [09:20] Sofia |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Limite máximo de payload de 64KB, gerando erro explícito sem truncamento | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Worker em processo separado da API (`src/worker.ts`) com `PrismaClient` próprio | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Reuso dos padrões existentes do projeto (módulo, UUID, `AppError`, `WEBHOOK_`, Zod, Pino) | TRANSCRICAO | [09:30] Larissa |
| PRD-DEP-01 | docs/PRD.md | Dependência | Reserva obrigatória de 2 dias úteis para revisão de segurança pela Sofia antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Documentação do portal de desenvolvedor atualizada por Marcos (deduplicação e uso via API) | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Suíte de testes existente (`vitest` e `supertest`) utilizada para validação unitária e de integração | CODIGO | package.json |
| PRD-RSK-01 | docs/PRD.md | Risco | Churn da Atlas Comercial caso a entrega ultrapasse o prazo comercial | TRANSCRICAO | [09:00] Marcos |
| PRD-RSK-02 | docs/PRD.md | Risco | Cliente não deduplicar eventos (*at-least-once*) e processar transições duplicadas | TRANSCRICAO | [09:25] Sofia |
| PRD-RSK-03 | docs/PRD.md | Risco | Vazamento de secret em logs (como já ocorreu em cliente); mitigado por secret única e redação | TRANSCRICAO | [09:22] Diego |
| PRD-RSK-04 | docs/PRD.md | Risco | Cliente lento travar throughput do worker; mitigado por timeout HTTP de 10 segundos | TRANSCRICAO | [09:42] Diego |
| PRD-RSK-05 | docs/PRD.md | Risco | Rajada de eventos (ex.: 50 pedidos/min) sem rate limiting por cliente | TRANSCRICAO | [09:38] Diego |
| PRD-RSK-06 | docs/PRD.md | Risco | Crescimento contínuo da outbox sem rotina de arquivamento após 30 dias | TRANSCRICAO | [09:08] Diego |
| PRD-TST-01 | docs/PRD.md | Validação | Padrão existente de testes de integração da API (autenticação e pedidos) como referência | CODIGO | tests/orders.test.ts |
| RFC-META-01 | docs/RFC.md | Metadado | Prazo estimado em 3 sprints com revisão de segurança de 2 dias úteis e participantes como revisores | TRANSCRICAO | [09:47] Larissa |
| RFC-PROP-01 | docs/RFC.md | Proposta | Arquitetura baseada em Transactional Outbox no MySQL com worker separado em polling de 2s | TRANSCRICAO | [09:48] Larissa |
| RFC-PROP-02 | docs/RFC.md | Proposta | Confirmação de alinhamento dos clientes pela PM após a reunião técnica | TRANSCRICAO | [09:49] Marcos |
| RFC-ALT-01 | docs/RFC.md | Alternativa | Disparo HTTP síncrono em `changeStatus` descartado por travar transações e gerar impasse de rollback | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa | Redis Streams descartado como *overengineering* operacional para time pequeno | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa | Trigger no MySQL descartado por ausência de `LISTEN/NOTIFY` nativo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa | Retry indefinido com backoff descartado por manter eventos presos indefinidamente | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa | Limite de 3 tentativas descartado (~30 min insuficiente para manutenção planejada de 2h) | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa | Status `failed` na própria outbox descartado em favor de tabela DLQ separada | TRANSCRICAO | [09:18] Diego |
| RFC-ALT-07 | docs/RFC.md | Alternativa | Secret global da plataforma descartada pelo alto raio de impacto em vazamento | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-08 | docs/RFC.md | Alternativa | Garantia *exactly-once* descartada por exigir coordenação bidirecional complexa | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-09 | docs/RFC.md | Alternativa | Renderizar payload apenas no envio descartado por perda de fidelidade histórica | TRANSCRICAO | [09:52] Larissa |
| RFC-OPEN-01 | docs/RFC.md | Questão em Aberto | Rate limiting de saída por cliente (ex.: 50 pedidos/min): observar em produção e decidir depois | TRANSCRICAO | [09:39] Larissa |
| RFC-OPEN-02 | docs/RFC.md | Questão em Aberto | Política de arquivamento e retenção da `webhook_outbox` (ex.: >30 dias) | TRANSCRICAO | [09:08] Diego |
| RFC-OPEN-03 | docs/RFC.md | Questão em Aberto | Estratégia de escala horizontal do worker (particionamento por `order_id` ou lock pessimista) | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-04 | docs/RFC.md | Questão em Aberto | Quando endurecer RBAC para o CRUD de configuração de webhooks | TRANSCRICAO | [09:37] Sofia |
| RFC-OPEN-05 | docs/RFC.md | Questão em Aberto | Alertas proativos por e-mail após falhas consecutivas (próxima fase) | TRANSCRICAO | [09:37] Larissa |
| RFC-OPEN-06 | docs/RFC.md | Questão em Aberto | Validação dos detalhes de geração de secret e HMAC durante a rotação de 24h | TRANSCRICAO | [09:46] Sofia |
| FDD-MOD-01 | docs/FDD.md | Modelo de Dados | Tabela `webhook_endpoints` (`url`, `secret`, `customer_id`, `active`, filtro de eventos e rotação) | TRANSCRICAO | [09:21] Bruno |
| FDD-MOD-02 | docs/FDD.md | Modelo de Dados | Tabela `webhook_outbox` com status (`PENDING`, `PROCESSING`, `FAILED`, `DELIVERED`) e índices em `status`/`created_at` | TRANSCRICAO | [09:08] Diego |
| FDD-MOD-03 | docs/FDD.md | Modelo de Dados | Tabela `webhook_deliveries` para histórico das últimas 100 entregas por webhook | TRANSCRICAO | [09:34] Marcos |
| FDD-MOD-04 | docs/FDD.md | Modelo de Dados | Tabela `webhook_dead_letter` separada com payload, motivo da falha e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-MOD-05 | docs/FDD.md | Modelo de Dados | Chaves primárias UUID (`@db.Char(36)`) seguindo o padrão das entidades existentes | TRANSCRICAO | [09:51] Larissa |
| FDD-FLX-01 | docs/FDD.md | Fluxo | Inserção do evento na outbox via função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` | TRANSCRICAO | [09:41] Bruno |
| FDD-FLX-02 | docs/FDD.md | Fluxo | Leitura em batch pequeno pelo worker a cada 2s em ordem de `created_at` | TRANSCRICAO | [09:09] Diego |
| FDD-FLX-03 | docs/FDD.md | Fluxo | Progressão de backoff exponencial (`1m`, `5m`, `30m`, `2h`, `12h`) até 5 tentativas de retry após a falha inicial | TRANSCRICAO | [09:17] Diego |
| FDD-FLX-04 | docs/FDD.md | Fluxo | Movimentação transacional para `webhook_dead_letter` após esgotar 5 retries | TRANSCRICAO | [09:18] Diego |
| FDD-FLX-05 | docs/FDD.md | Fluxo | Replay manual da DLQ reenfileirando na outbox com auditoria em log do usuário `ADMIN` | TRANSCRICAO | [09:36] Sofia |
| FDD-CTR-01 | docs/FDD.md | Contrato HTTP | `POST /api/v1/webhooks` para cadastro com retorno da secret gerada e validação HTTPS | TRANSCRICAO | [09:31] Marcos |
| FDD-CTR-02 | docs/FDD.md | Contrato HTTP | `GET /api/v1/webhooks` para listagem paginada por `customerId` | TRANSCRICAO | [09:33] Bruno |
| FDD-CTR-03 | docs/FDD.md | Contrato HTTP | `PATCH /api/v1/webhooks/:id` para atualização parcial (url, events, active) | TRANSCRICAO | [09:33] Bruno |
| FDD-CTR-04 | docs/FDD.md | Contrato HTTP | `DELETE /api/v1/webhooks/:id` para remoção do endpoint (`204 No Content`) | TRANSCRICAO | [09:33] Bruno |
| FDD-CTR-05 | docs/FDD.md | Contrato HTTP | `POST /api/v1/webhooks/:id/rotate-secret` para rotação de secret com janela de 24h | TRANSCRICAO | [09:21] Sofia |
| FDD-CTR-06 | docs/FDD.md | Contrato HTTP | `GET /api/v1/webhooks/:id/deliveries` retornando até as últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-CTR-07 | docs/FDD.md | Contrato HTTP | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` restrito a role `ADMIN` | TRANSCRICAO | [09:35] Diego |
| FDD-CTR-08 | docs/FDD.md | Contrato Outbound | Payload JSON sem `items` + headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type` | TRANSCRICAO | [09:44] Sofia |
| FDD-CTR-09 | docs/FDD.md | Contrato HTTP | Prefixo global `/api/v1` aplicado a todas as rotas registradas em `src/app.ts` | CODIGO | src/app.ts |
| FDD-ERR-01 | docs/FDD.md | Erro | Código `WEBHOOK_NOT_FOUND` (404) no padrão `WEBHOOK_*` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Erro | Código `WEBHOOK_INVALID_URL` (400) para URLs não-HTTPS ou inválidas | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-03 | docs/FDD.md | Erro | Código `WEBHOOK_SECRET_REQUIRED` quando secret estiver ausente | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-04 | docs/FDD.md | Erro | Código `WEBHOOK_PAYLOAD_TOO_LARGE` (422) para payload acima de 64KB sem truncamento | TRANSCRICAO | [09:23] Sofia |
| FDD-ERR-05 | docs/FDD.md | Erro | Prefixo `WEBHOOK_` padronizado para todos os códigos de erro do módulo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERR-06 | docs/FDD.md | Erro | Reuso de `AppError` (direto para `404` com `WEBHOOK_*`) e subclasses de `http-errors.ts` (`BadRequestError`, `UnprocessableEntityError`, etc.) | CODIGO | src/shared/errors/app-error.ts |
| FDD-ERR-07 | docs/FDD.md | Erro | Subclasses de erro de domínio existentes (`InvalidStatusTransitionError`, `InsufficientStockError`) como modelo | CODIGO | src/shared/errors/http-errors.ts |
| FDD-ERR-08 | docs/FDD.md | Erro | Tratamento centralizado de `AppError`, `ZodError` e erros Prisma (`P2002`, `P2025`) | CODIGO | src/middlewares/error.middleware.ts |
| FDD-ERR-09 | docs/FDD.md | Erro | Código `WEBHOOK_CUSTOMER_NOT_FOUND` (404, proposto) quando `customerId` informado não existe | TRANSCRICAO | [09:32] Larissa |
| FDD-ERR-10 | docs/FDD.md | Erro | Código `WEBHOOK_INVALID_STATUS_FILTER` (400, proposto) para filtro de status vazio ou inválido | TRANSCRICAO | [09:33] Marcos |
| FDD-ERR-11 | docs/FDD.md | Erro | Código `WEBHOOK_DEAD_LETTER_NOT_FOUND` (404, proposto) no replay de registro inexistente na DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-ERR-12 | docs/FDD.md | Erro | Código `WEBHOOK_DELIVERY_FAILED` (interno, proposto) para falha de rede, TLS ou HTTP não-2xx | TRANSCRICAO | [09:15] Diego |
| FDD-ERR-13 | docs/FDD.md | Erro | Código `WEBHOOK_DELIVERY_TIMEOUT` (interno, proposto) quando endpoint excede timeout de 10s | TRANSCRICAO | [09:42] Diego |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout HTTP outbound de 10 segundos para evitar travar o worker | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Retry exponencial com teto de 5 tentativas de retry após a falha inicial e fallback manual via DLQ | TRANSCRICAO | [09:15] Diego |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Log estruturado de auditoria no replay manual da DLQ identificando o usuário `ADMIN` | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Reuso do logger Pino com necessidade de adicionar `secret`, `previousSecret` e `x-signature` em `redactPaths` | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | Correlação via `X-Request-Id` (`req.id`) gerado pelo middleware de request logging | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-INT-01 | docs/FDD.md | Integração | Extensão da transação `OrderService.changeStatus` (`TxClient`) para chamar `publishWebhookEvent` | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | Registro do novo módulo de webhooks e rotas admin no roteador central `/api/v1` | CODIGO | src/routes/index.ts |
| FDD-INT-03 | docs/FDD.md | Integração | Instanciação de repository/service/controller de webhooks em `buildControllers(prisma)` | CODIGO | src/app.ts |
| FDD-INT-04 | docs/FDD.md | Integração | Molde de `bootstrap()` e *graceful shutdown* (`SIGINT`/`SIGTERM`) para o novo `src/worker.ts` | CODIGO | src/server.ts |
| FDD-INT-05 | docs/FDD.md | Integração | Factory `createPrismaClient()` para instância dedicada de `PrismaClient` no worker | CODIGO | src/config/database.ts |
| FDD-INT-06 | docs/FDD.md | Integração | Schema de variáveis de ambiente Zod (`envSchema`) para parâmetros do worker | CODIGO | src/config/env.ts |
| FDD-INT-07 | docs/FDD.md | Integração | Middlewares `authenticate` e `requireRole('ADMIN')` para proteção das rotas e replay da DLQ | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-08 | docs/FDD.md | Integração | Middleware `validate({ body, query, params })` baseado em Zod para schemas de webhook | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-09 | docs/FDD.md | Integração | Helper `paginated(...)` e `PaginatedResponse<T>` para listagem de webhooks e entregas | CODIGO | src/shared/http/response.ts |
| FDD-INT-10 | docs/FDD.md | Integração | Schemas e modelos Prisma em MySQL com `@id @default(uuid()) @db.Char(36)` e `@@map` | CODIGO | prisma/schema.prisma |
| FDD-INT-11 | docs/FDD.md | Integração | Adição do script `"worker"` no `package.json` mantendo runtime Node `>=20` | CODIGO | package.json |
| FDD-INT-12 | docs/FDD.md | Integração | Exemplo real de uso de `requireRole('ADMIN')` nas rotas de usuários | CODIGO | src/modules/users/user.routes.ts |
| FDD-INT-13 | docs/FDD.md | Integração | Padrão `204 No Content` em `DELETE` replicado de `OrderController.delete` | CODIGO | src/modules/orders/order.controller.ts |
| FDD-DEP-01 | docs/FDD.md | Dependência | Separação do `PrismaClient` por processo Node.js compartilhando `DATABASE_URL` | TRANSCRICAO | [09:30] Bruno |
| FDD-DEP-02 | docs/FDD.md | Dependência | Novo entry-point `src/worker.ts` e script `npm run worker` no projeto | TRANSCRICAO | [09:11] Larissa |
| ADR-001 | docs/adrs/ADR-001-padrao-outbox-no-mysql.md | Decisão | Adoção do padrão Transactional Outbox no MySQL existente dentro da transação de pedidos | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT1 | docs/adrs/ADR-001-padrao-outbox-no-mysql.md | Trade-off | Descarte do envio HTTP síncrono em `changeStatus` por risco de travamento e rollback | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT2 | docs/adrs/ADR-001-padrao-outbox-no-mysql.md | Trade-off | Descarte de Redis Streams por complexidade operacional (*overengineering*) | TRANSCRICAO | [09:07] Larissa |
| ADR-001-COD | docs/adrs/ADR-001-padrao-outbox-no-mysql.md | Referência de Código | Transação `this.prisma.$transaction` em `OrderService.changeStatus` | CODIGO | src/modules/orders/order.service.ts |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker em processo separado (`src/worker.ts`) executando polling de 2 segundos | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT1 | docs/adrs/ADR-002-worker-separado-em-polling.md | Trade-off | Descarte de triggers MySQL por ausência de `LISTEN/NOTIFY` nativo | TRANSCRICAO | [09:09] Diego |
| ADR-002-SLA | docs/adrs/ADR-002-worker-separado-em-polling.md | Restrição | Polling de 2s aceito como latência mínima no pior caso para atender meta `< 10s` | TRANSCRICAO | [09:10] Marcos |
| ADR-003 | docs/adrs/ADR-003-politica-de-retry-backoff-e-dlq.md | Decisão | 5 tentativas de retry após a falha inicial com backoff `1m`, `5m`, `30m`, `2h`, `12h` e DLQ em tabela separada | TRANSCRICAO | [09:17] Larissa |
| ADR-003-ALT1 | docs/adrs/ADR-003-politica-de-retry-backoff-e-dlq.md | Trade-off | Descarte de retry indefinido e de teto de 3 tentativas (insuficiente para manutenção de 2h) | TRANSCRICAO | [09:16] Diego |
| ADR-003-DLQ | docs/adrs/ADR-003-politica-de-retry-backoff-e-dlq.md | Decisão | Replay manual da DLQ restrito à role `ADMIN` via `requireRole` com auditoria | TRANSCRICAO | [09:36] Larissa |
| ADR-004 | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md | Decisão | Assinatura HMAC-SHA256 sobre payload com secret única por endpoint e rotação de 24h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-ALT1 | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md | Trade-off | Descarte de secret global da plataforma por raio de impacto em vazamento | TRANSCRICAO | [09:21] Sofia |
| ADR-004-SEC | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md | Restrição | TLS obrigatório (`https://`) e revisão de segurança de 2 dias úteis antes do deploy | TRANSCRICAO | [09:23] Sofia |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Decisão | Garantia de entrega *at-least-once* com `X-Event-Id` UUID para deduplicação pelo cliente | TRANSCRICAO | [09:26] Larissa |
| ADR-005-ALT1 | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Trade-off | Descarte de *exactly-once* em favor do padrão de mercado (Stripe, GitHub) | TRANSCRICAO | [09:25] Diego |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Reuso de `src/modules/webhooks/`, `AppError`, `WEBHOOK_`, Zod, Pino e `errorMiddleware` | TRANSCRICAO | [09:27] Bruno |
| ADR-006-ALT1 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Trade-off | Função pura `publishWebhookEvent(tx, ...)` em vez de injetar `WebhookRepository` em `OrderService` | TRANSCRICAO | [09:41] Diego |
| ADR-006-COD | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Referência de Código | Estrutura modular existente (`controller`, `service`, `repository`, `routes`, `schemas`) | CODIGO | src/modules/orders/order.routes.ts |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-e-filtragem-na-insercao.md | Decisão | Persistir snapshot JSON renderizado na inserção da outbox em vez de montar no envio | TRANSCRICAO | [09:52] Diego |
| ADR-007-FLT | docs/adrs/ADR-007-snapshot-do-payload-e-filtragem-na-insercao.md | Decisão | Filtrar eventos pelos status assinados na inserção da outbox (não insere sem assinatura ativa) | TRANSCRICAO | [09:34] Diego |
| ADR-007-PAY | docs/adrs/ADR-007-snapshot-do-payload-e-filtragem-na-insercao.md | Decisão | Payload enxuto sem `items` (cliente consulta `GET /api/v1/orders/:id` se precisar de detalhes) | TRANSCRICAO | [09:44] Bruno |
| ADR-008 | docs/adrs/ADR-008-ordenacao-implicita-por-pedido-em-single-worker.md | Decisão | Topologia *single-worker* com ordenação implícita por `order_id` via `created_at` | TRANSCRICAO | [09:12] Diego |
| ADR-008-LIM | docs/adrs/ADR-008-ordenacao-implicita-por-pedido-em-single-worker.md | Restrição | Ausência de garantia de ordenação global documentada como limitação conhecida | TRANSCRICAO | [09:14] Marcos |

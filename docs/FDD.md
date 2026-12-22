# FDD — Feature Design Document: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
|---|---|
| **Feature** | Sistema de Webhooks *Outbound* de Notificação de Pedidos |
| **Versão** | 1.0 |
| **Base arquitetural** | [docs/RFC.md](RFC.md) e ADRs [ADR-001](adrs/ADR-001-padrao-outbox-no-mysql.md) a [ADR-008](adrs/ADR-008-ordenacao-implicita-por-pedido-em-single-worker.md) |
| **Base de código** | `order-management-api` (Node.js `>=20`, TypeScript 5.6, Express 4.21, Prisma 5.22, MySQL) |
| **Prazo estimado** | 3 sprints (incluindo 2 dias úteis de revisão de segurança pela Sofia) (`[09:46]–[09:47]`) |

> **Convenção de transparência:** itens marcados com **(proposto)** representam nomes de rotas, campos, colunas, métricas ou códigos de erro derivados diretamente dos requisitos da reunião e das convenções do repositório para tornar o FDD acionável para implementação. Tudo o mais reflete decisões explícitas da `TRANSCRICAO.md` ou código existente.

---

## 1. Contexto e motivação técnica

O Order Management System (OMS) gerencia o ciclo de vida de pedidos em `src/modules/orders/order.service.ts` usando transações Prisma sobre MySQL. Atualmente não existe qualquer mecanismo de publicação de eventos ou notificações externas. Clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) consultam `GET /api/v1/orders` em *polling* contínuo para descobrir mudanças de status (`[09:00] Marcos`).

Este documento especifica **como implementar** o subsistema de webhooks *outbound* com latência abaixo de 10 segundos (`[09:02] Marcos`), atomicidade transacional via Outbox no MySQL, worker isolado em processo separado, segurança HMAC-SHA256 com rotação de *secret*, retry com backoff exponencial, DLQ com replay auditado e reuso máximo dos padrões do repositório.

---

## 2. Objetivos técnicos

1. **Atomicidade pedido ↔ evento:** garantir que nenhuma transição de status em `OrderService.changeStatus` seja commitada sem o registro correspondente na `webhook_outbox` (quando houver webhook ativo inscrito naquele status), e que qualquer falha na outbox cause rollback completo da transação (`[09:06]`, `[09:40]–[09:41]`).
2. **Latência inferior a 10 segundos:** entregar eventos via worker em polling de **2 segundos** (`[09:02]`, `[09:09]–[09:10]`) com timeout HTTP de **10 segundos** (`[09:42]`).
3. **Isolamento de processos:** rodar o worker em `src/worker.ts` (script `npm run worker`) com instância própria de `PrismaClient` (`[09:11]`, `[09:28]–[09:30]`).
4. **Confiabilidade e recuperabilidade:** entrega *at-least-once* com `X-Event-Id`, 5 tentativas de retry (`1m`, `5m`, `30m`, `2h`, `12h`), tabela `webhook_dead_letter` separada e replay manual exclusivo para `ADMIN` (`[09:15]–[09:18]`, `[09:24]–[09:26]`, `[09:36]`).
5. **Segurança e integridade:** TLS obrigatório (`https://`), assinatura `HMAC-SHA256` por endpoint com *secret* única, rotação com *grace period* de 24h e limite de payload de 64KB (`[09:20]–[09:24]`).
6. **Aderência total ao repositório:** módulo `src/modules/webhooks/` seguindo a arquitetura existente, `AppError` com prefixo `WEBHOOK_`, Zod, Pino e `errorMiddleware` (`[09:27]–[09:30]`).

---

## 3. Escopo e exclusões

### Incluído
- CRUD autenticado de configurações de webhook por `customerId` (`POST`, `GET`, `PATCH`, `DELETE`).
- Rotação de *secret* por endpoint com *grace period* de 24 horas.
- Histórico de entregas por webhook (`GET /api/v1/webhooks/:id/deliveries`, até as últimas 100 entregas).
- Função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` integrada em `OrderService.changeStatus`.
- Tabelas no MySQL (via Prisma): configuração de webhooks, `webhook_outbox`, registro de entregas e `webhook_dead_letter` (todas com PK UUID `@db.Char(36)`).
- Worker em processo separado (`src/worker.ts` + lógica em `src/modules/webhooks/webhook.worker.ts`).
- Endpoint administrativo de replay manual da DLQ (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`) com `requireRole('ADMIN')` e log de auditoria.

### Excluído (fora de escopo desta entrega)
- Webhooks *inbound* (recebimento de eventos dos clientes) (`[09:02]–[09:03]`).
- Arquivamento/expurgo automático de linhas entregues da `webhook_outbox` (ex.: após 30 dias) (`[09:08]`).
- Garantia de ordenação global ou suporte a múltiplos workers em paralelo (`[09:12]–[09:13]`).
- Notificação por e-mail em caso de falhas consecutivas (`[09:37]–[09:38]`).
- Rate limiting de envio por cliente (observar e decidir depois) (`[09:38]–[09:39]`).
- Dashboard visual/painel frontend para clientes (`[09:39]–[09:40]`).
- Endurecimento de RBAC para o CRUD de configuração (qualquer usuário autenticado pode gerenciar na v1; apenas replay exige `ADMIN`) (`[09:36]–[09:37]`).
- Inclusão da lista de `items` do pedido no payload JSON (`[09:43]`).

---

## 4. Fluxos detalhados (criação do evento na outbox, processamento pelo worker, retry, DLQ)

### 4.1 Criação do evento na outbox (dentro de `OrderService.changeStatus`)

1. `OrderService.changeStatus(id, input, userId)` abre `this.prisma.$transaction(async (tx) => ...)`.
2. Valida existência do pedido, `from !== to`, `canTransition(from, to)` e executa débito/reposição de estoque se aplicável (`shouldDebitStock` / `shouldReplenishStock`).
3. Atualiza `orders.status` e cria registro em `order_status_history`.
4. Chama `publishWebhookEvent(tx, refreshed, from, to)` (`[09:41] Bruno`):
   - Busca `webhook_endpoints` ativos (`active = true`) do `order.customerId`.
   - **Filtra na inserção:** seleciona apenas endpoints cuja lista `events` contenha `to` (`[09:33]–[09:34]`). Se nenhum endpoint assinar esse status, retorna sem inserir linhas.
   - Para cada endpoint elegível:
     - Gera `eventId = uuidv4()` (`[09:25] Diego`).
     - Monta o snapshot JSON enxuto (`event_id`, `event_type: "order.status_changed"`, `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents`) (`[09:43]`, `[09:52]`).
     - Serializa e valida tamanho em bytes UTF-8: se **> 65.536 bytes (64KB)**, lança `WebhookPayloadTooLargeError` (`WEBHOOK_PAYLOAD_TOO_LARGE`) — **não trunca** (`[09:23]–[09:24]`).
     - Insere uma linha em `webhook_outbox` com `id = eventId`, `status = PENDING`, `attempts = 0`, `nextAttemptAt = now()`.
5. Se qualquer passo da inserção falhar, a transação Prisma sofre **rollback completo** (nem status, nem histórico, nem estoque são persistidos) (`[09:40]–[09:41]`).

> **Nota de granularidade de `event_id`:** como cada endpoint elegível gera uma linha própria na `webhook_outbox`, cada entrega possui seu próprio UUID (`event_id`), ciclo de retry e histórico independentes. Assim, a falha de um endpoint do cliente não atrasa nem reenvia eventos para outro endpoint saudável do mesmo cliente.

### 4.2 Processamento pelo worker (`src/worker.ts`)

```mermaid
sequenceDiagram
    participant W as Worker (src/worker.ts)
    participant DB as MySQL (PrismaClient próprio)
    participant C as Endpoint HTTPS do Cliente

    loop A cada 2 segundos (polling)
        W->>DB: SELECT batch (status=PENDING, nextAttemptAt<=NOW()) ORDER BY createdAt ASC
        alt Há eventos pendentes
            W->>DB: UPDATE status = PROCESSING
            W->>W: Verifica secret ativa (e rotação 24h) + gera X-Timestamp + HMAC-SHA256
            W->>C: POST url (timeout 10s, headers X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id)
            alt HTTP 2xx
                W->>DB: INSERT webhook_deliveries (success=true, durationMs, status, body)
                W->>DB: UPDATE webhook_outbox SET status = DELIVERED
            else Timeout / erro de rede / HTTP não-2xx
                W->>DB: INSERT webhook_deliveries (success=false, durationMs, status/error)
                alt attempts < 5
                    W->>DB: UPDATE status = PENDING, attempts += 1, nextAttemptAt = agora + backoff[attempts]
                else attempts == 5 (esgotado)
                    W->>DB: TRANSACTION: INSERT webhook_dead_letter + UPDATE webhook_outbox SET status = FAILED
                end
            end
        end
    end
```

- **Tamanho do batch (proposto):** `20` eventos por ciclo (parametrizável via env), garantindo lote pequeno como pedido em `[09:08] Diego`.
- **Single-worker:** apenas uma instância de `src/worker.ts` deve ser executada na v1 para preservar ordenação implícita por `order_id` (`[09:12]–[09:13]`, ver [ADR-008](adrs/ADR-008-ordenacao-implicita-por-pedido-em-single-worker.md)).
- **Assinatura HMAC-SHA256:** calculada com `crypto.createHmac('sha256', secret)` sobre o corpo JSON serializado (e enviada em `X-Signature`). O detalhe exato da convenção de verificação durante o *grace period* de 24h (ex.: se o header suportará dupla assinatura ou qual secret usar) será validado na revisão de segurança de 2 dias úteis da Sofia (`[09:21]–[09:22]`, `[09:46]`).
- **Segurança de resposta salva em `webhook_deliveries`:** recomenda-se limitar o tamanho armazenado do `responseBody` (ex.: primeiros bytes/caracteres) para evitar crescimento descontrolado no MySQL por respostas HTML extensas de proxies.
- **Shutdown gracioso e recuperação de `PROCESSING`:** ao receber `SIGINT`/`SIGTERM` (mesmo padrão de `src/server.ts`), o worker interrompe o agendamento do próximo polling, aguarda a conclusão do evento em andamento e executa `prisma.$disconnect()`. Em caso de queda abrupta (`SIGKILL`/OOM) durante um envio, eventos que ficarem presos em `PROCESSING` devem ser recuperados (ex.: redefinindo para `PENDING` registros em `PROCESSING` na inicialização do *single-worker* ou cujo `updatedAt` exceda um *visibility timeout* superior ao timeout HTTP de 10s) **(proposto)**.

### 4.3 Fluxo de retry e backoff exponencial

Os intervalos de backoff após cada falha seguem exatamente `[09:17] Diego`:

| Tentativa de retry | Espera após a falha anterior | Tempo acumulado aproximado | Ação se falhar novamente |
|---|---|---|---|
| Envio inicial (`attempts = 0`) | Imediato (próximo ciclo de 2s) | ~2s | Agenda retry #1 (+1 min) |
| Retry #1 (`attempts = 1`) | **1 minuto** | ~1 min | Agenda retry #2 (+5 min) |
| Retry #2 (`attempts = 2`) | **5 minutos** | ~6 min | Agenda retry #3 (+30 min) |
| Retry #3 (`attempts = 3`) | **30 minutos** | ~36 min | Agenda retry #4 (+2 h) |
| Retry #4 (`attempts = 4`) | **2 horas** | ~2 h 36 min | Agenda retry #5 (+12 h) |
| Retry #5 (`attempts = 5`) | **12 horas** | **~14 h 36 min** (~15 h) | Move para `webhook_dead_letter` |

### 4.4 Fluxo de Dead Letter Queue (DLQ) e Replay Manual

1. Quando a última tentativa (`attempts = 5`) falha, o worker executa uma transação Prisma:
   - Insere registro em `webhook_dead_letter` com `originalOutboxId`, `webhookEndpointId`, `eventId`, `orderId`, `payload` (snapshot original), `failureReason`, `attempts` e `failedAt`.
   - Atualiza `webhook_outbox.status = FAILED` (e `lastError`).
2. Um usuário com role **`ADMIN`** aciona `POST /api/v1/admin/webhooks/dead-letter/:id/replay`.
3. O serviço valida existência da entrada na DLQ (`WEBHOOK_DEAD_LETTER_NOT_FOUND` se inexistente) e, em transação:
   - Reativa a linha original na `webhook_outbox` (`WHERE id = deadLetter.originalOutboxId`), atualizando `status = PENDING`, `attempts = 0`, `nextAttemptAt = now()` e `lastError = null` — preservando o `eventId` original (PK da outbox, sem conflito `P2002`) e o `payload` snapshot para garantir deduplicação pelo cliente via `X-Event-Id`.
   - Atualiza `replayedAt` e `replayedById` na `webhook_dead_letter`.
   - Registra log estruturado de auditoria via Pino (`event: 'webhook_dlq_replayed'`, `deadLetterId`, `eventId`, `adminUserId: req.user.id`, `requestId`) (`[09:36] Sofia`).

---

## 5. Contratos públicos (endpoints HTTP com payloads de exemplo, headers, status codes, semântica)

> **Prefixo de rota:** em `src/app.ts` (`app.use('/api/v1', buildApiRouter(controllers))`), todas as rotas da API são expostas sob `/api/v1`. Na transcrição os caminhos aparecem abreviados (ex.: `GET /webhooks/:id/deliveries`, `POST /admin/webhooks/dead-letter/:id/replay`), mas na implementação serão montados em `/api/v1/...`.
> **Autenticação:** todos os endpoints abaixo usam `authenticate` (`Authorization: Bearer <jwt>`). O `customerId` **não** é extraído do JWT; é enviado explicitamente no body ou query string (`[09:31]–[09:32] Larissa`).

### 5.1 `POST /api/v1/webhooks` — Cadastrar endpoint de webhook

- **Permissão:** qualquer usuário autenticado (`ADMIN` ou `OPERATOR`) (`[09:36]–[09:37]`).
- **Headers:** `Authorization: Bearer <jwt>`, `Content-Type: application/json`.
- **Semântica:** cria um endpoint ativo para o `customerId` informado, gera uma `secret` única criptograficamente aleatória e a devolve **apenas na resposta de criação** (`[09:31] Marcos`). A `url` deve usar `https://` (`[09:23] Sofia`).

**Request:**
```json
{
  "customerId": "8f2a4c10-6b9e-4d5a-9b12-1e3f5a7c9d01",
  "url": "https://api.atlascomercial.com.br/webhooks/orders",
  "events": ["PAID", "PROCESSING", "SHIPPED", "DELIVERED"],
  "active": true
}
```

**Response (`201 Created`):**
```json
{
  "id": "c41d9a2b-1234-4f6a-8c9d-0123456789ab",
  "customerId": "8f2a4c10-6b9e-4d5a-9b12-1e3f5a7c9d01",
  "url": "https://api.atlascomercial.com.br/webhooks/orders",
  "events": ["PAID", "PROCESSING", "SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_9f8e7d6c5b4a3210fedcba9876543210",
  "createdAt": "2026-11-05T14:20:00.000Z",
  "updatedAt": "2026-11-05T14:20:00.000Z"
}
```
**Response (`400 Bad Request`):**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      {
        "path": "url",
        "message": "Webhook URL must use https://"
      }
    ]
  }
}
```
- **Status codes:** `201 Created`, `400 Bad Request` (`VALIDATION_ERROR` / `WEBHOOK_INVALID_URL` / `WEBHOOK_INVALID_STATUS_FILTER`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_CUSTOMER_NOT_FOUND`).

---

### 5.2 `GET /api/v1/webhooks` — Listar webhooks de um cliente

- **Permissão:** qualquer usuário autenticado.
- **Query params:** `customerId` (UUID, obrigatório ou filtro — `[09:33] Bruno`), `active` (boolean opcional), `page` (default `1`), `pageSize` (default `20`, max `100`).
- **Semântica:** retorna lista paginada no formato padrão `paginated(...)` de `src/shared/http/response.ts`. **Nunca expõe `secret` nem `previousSecret`**.

**Response (`200 OK`):**
```json
{
  "data": [
    {
      "id": "c41d9a2b-1234-4f6a-8c9d-0123456789ab",
      "customerId": "8f2a4c10-6b9e-4d5a-9b12-1e3f5a7c9d01",
      "url": "https://api.atlascomercial.com.br/webhooks/orders",
      "events": ["PAID", "PROCESSING", "SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-11-05T14:20:00.000Z",
      "updatedAt": "2026-11-05T14:20:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```
**Response (`401 Unauthorized`):**
```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Missing or invalid Authorization header"
  }
}
```
- **Status codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`.

---

### 5.3 `PATCH /api/v1/webhooks/:id` — Atualizar endpoint de webhook

- **Permissão:** qualquer usuário autenticado.
- **Semântica:** atualização parcial de `url` (revalida `https://`), `events` e/ou `active` (`[09:33] Bruno`). Não altera `secret` (rotação tem endpoint dedicado).

**Request:**
```json
{
  "events": ["SHIPPED", "DELIVERED"],
  "active": true
}
```

**Response (`200 OK`):**
```json
{
  "id": "c41d9a2b-1234-4f6a-8c9d-0123456789ab",
  "customerId": "8f2a4c10-6b9e-4d5a-9b12-1e3f5a7c9d01",
  "url": "https://api.atlascomercial.com.br/webhooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-11-05T14:20:00.000Z",
  "updatedAt": "2026-11-06T09:10:00.000Z"
}
```
**Response (`404 Not Found`):**
```json
{
  "error": {
    "code": "WEBHOOK_NOT_FOUND",
    "message": "Webhook endpoint not found"
  }
}
```
- **Status codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR` / `WEBHOOK_INVALID_URL`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 5.4 `DELETE /api/v1/webhooks/:id` — Remover endpoint de webhook

- **Permissão:** qualquer usuário autenticado.
- **Semântica:** remove o cadastro do endpoint (`[09:33] Bruno`). Retorna `204 No Content`, seguindo o padrão de `OrderController.delete` (`src/modules/orders/order.controller.ts`).

**Response (`204 No Content`):** sem corpo (`res.status(204).send()`).

**Response (`404 Not Found`):**
```json
{
  "error": {
    "code": "WEBHOOK_NOT_FOUND",
    "message": "Webhook endpoint not found"
  }
}
```
- **Status codes:** `204 No Content`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 5.5 `POST /api/v1/webhooks/:id/rotate-secret` *(path proposto)* — Rotacionar secret

- **Permissão:** qualquer usuário autenticado (`[09:21] Sofia`).
- **Semântica:** gera nova `secret`, move a atual para `previousSecret` com `previousSecretExpiresAt = agora + 24h` (*grace period* de 24 horas para migração sem downtime — `[09:21]–[09:22] Sofia`).

**Request:** corpo vazio (`{}`).

**Response (`200 OK`):**
```json
{
  "id": "c41d9a2b-1234-4f6a-8c9d-0123456789ab",
  "secret": "whsec_new_0123456789abcdef0123456789abcdef",
  "previousSecretExpiresAt": "2026-11-07T09:10:00.000Z"
}
```
- **Status codes:** `200 OK`, `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`), `409 Conflict` (`WEBHOOK_ROTATION_IN_PROGRESS` — opcional, a confirmar na revisão da Sofia).

---

### 5.6 `GET /api/v1/webhooks/:id/deliveries` — Histórico das últimas 100 entregas

- **Permissão:** qualquer usuário autenticado (`[09:34] Marcos`).
- **Semântica:** retorna as **últimas 100 entregas** ordenadas por `createdAt DESC`, contendo resultado (sucesso/falha), tentativa, payload enviado, status/corpo da resposta e tempo de resposta (`durationMs`).

**Response (`200 OK`):**
```json
{
  "data": [
    {
      "id": "a1b2c3d4-5678-4abc-9def-001122334455",
      "eventId": "7e6d5c4b-3210-4fed-8cba-998877665544",
      "attempt": 1,
      "success": true,
      "requestPayload": {
        "event_id": "7e6d5c4b-3210-4fed-8cba-998877665544",
        "event_type": "order.status_changed",
        "timestamp": "2026-11-06T11:00:00.123Z",
        "order_id": "f0e1d2c3-b4a5-4678-9012-3456789abcde",
        "order_number": "ORD-000042",
        "from_status": "PAID",
        "to_status": "SHIPPED",
        "customer_id": "8f2a4c10-6b9e-4d5a-9b12-1e3f5a7c9d01",
        "total_cents": 159900
      },
      "responseStatus": 200,
      "responseBody": "{\"ok\":true}",
      "durationMs": 184,
      "errorMessage": null,
      "createdAt": "2026-11-06T11:00:01.950Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 100,
    "total": 1,
    "totalPages": 1
  }
}
```
**Response (`404 Not Found`):**
```json
{
  "error": {
    "code": "WEBHOOK_NOT_FOUND",
    "message": "Webhook endpoint not found"
  }
}
```
- **Status codes:** `200 OK`, `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 5.7 `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — Replay manual da DLQ

- **Permissão:** **apenas role `ADMIN`** via `requireRole('ADMIN')` (`[09:35]–[09:36]`).
- **Semântica:** reenfileira o evento da `webhook_dead_letter` na `webhook_outbox` como `PENDING` e registra log de auditoria com o `id` do usuário admin (`[09:18]`, `[09:36]`).

**Request:** corpo vazio (`{}`).

**Response (`202 Accepted`):**
```json
{
  "deadLetterId": "d9e8f7a6-5432-4109-8fed-cba987654321",
  "outboxId": "7e6d5c4b-3210-4fed-8cba-998877665544",
  "eventId": "7e6d5c4b-3210-4fed-8cba-998877665544",
  "status": "PENDING",
  "replayedById": "11111111-2222-3333-4444-555555555555",
  "replayedAt": "2026-11-07T15:30:00.000Z"
}
```
**Response (`403 Forbidden`):**
```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "Insufficient permissions"
  }
}
```
- **Status codes:** `202 Accepted`, `401 Unauthorized`, `403 Forbidden` (`FORBIDDEN` — operador sem role `ADMIN`), `404 Not Found` (`WEBHOOK_DEAD_LETTER_NOT_FOUND`), `409 Conflict` (`WEBHOOK_DLQ_ALREADY_REPLAYED` — caso se deseje bloquear duplo replay acidental; sujeito à confirmação).

---

### 5.8 Contrato Outbound (Worker → Endpoint HTTPS do Cliente)

**Método e destino:** `POST <webhook_endpoint.url>` (TLS obrigatório, timeout de 10s).

**Headers obrigatórios (`[09:44]–[09:45]`):**

| Header | Exemplo | Finalidade |
|---|---|---|
| `Content-Type` | `application/json` | Formato do corpo |
| `X-Event-Id` | `7e6d5c4b-3210-4fed-8cba-998877665544` | UUID único do evento para deduplicação (*at-least-once*) |
| `X-Signature` | `<hex HMAC-SHA256>` | Assinatura HMAC-SHA256 do payload bruto com a *secret* do endpoint |
| `X-Timestamp` | `2026-11-06T11:00:01.766Z` | Timestamp do envio para detecção de *replay attack* |
| `X-Webhook-Id` | `c41d9a2b-1234-4f6a-8c9d-0123456789ab` | ID do cadastro do webhook (útil para clientes com múltiplos endpoints) |

**Payload JSON (`[09:43] Diego`, sem `items`):**
```json
{
  "event_id": "7e6d5c4b-3210-4fed-8cba-998877665544",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-06T11:00:00.123Z",
  "order_id": "f0e1d2c3-b4a5-4678-9012-3456789abcde",
  "order_number": "ORD-000042",
  "from_status": "PAID",
  "to_status": "SHIPPED",
  "customer_id": "8f2a4c10-6b9e-4d5a-9b12-1e3f5a7c9d01",
  "total_cents": 159900
}
```
- **Sucesso:** qualquer resposta HTTP `2xx` dentro de 10 segundos.
- **Falha (aciona retry/DLQ):** timeout (`>10s`), erro de rede/DNS/TLS ou qualquer status HTTP fora de `2xx`.

**Exemplo de resposta de erro do endpoint do cliente (`503 Service Unavailable`):**
```json
{
  "error": "Service temporarily unavailable"
}
```
*(Qualquer resposta fora de `2xx` como esta tem seu `responseStatus` e `responseBody` registrados em `webhook_deliveries` com `success: false`, disparando a política de retry com backoff exponencial.)*

---

## 6. Matriz de erros previstos com códigos no padrão WEBHOOK_*

Todas as classes herdam de `AppError` (`src/shared/errors/app-error.ts`) e das subclasses de `src/shared/errors/http-errors.ts`, sendo serializadas automaticamente pelo `errorMiddleware` (`src/middlewares/error.middleware.ts`) no formato `{ "error": { "code", "message", "details?" } }`.

| Código | HTTP | Classe base sugerida | Quando ocorre | Origem |
|---|---|---|---|---|
| `WEBHOOK_NOT_FOUND` | `404` | `AppError` (status `404`) | Endpoint de webhook não encontrado pelo `id` em `GET`, `PATCH`, `DELETE`, `rotate-secret` ou `deliveries`. | `[09:28] Bruno` (explícito) |
| `WEBHOOK_INVALID_URL` | `400` | `BadRequestError` / `AppError` | URL não utiliza protocolo `https://` ou é inválida na validação Zod. | `[09:23] Sofia`, `[09:28] Bruno` (explícito) |
| `WEBHOOK_SECRET_REQUIRED` | `400` / `500` | `AppError` | Tentativa de assinatura ou operação de webhook sem *secret* presente/configurada. | `[09:28] Bruno` (explícito) |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | `422` | `UnprocessableEntityError` | Snapshot JSON serializado excede 64KB (65.536 bytes). Erro explícito sem truncamento. | `[09:23]–[09:24]` (proposto) |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | `404` | `AppError` (status `404`) | `customerId` informado na criação do webhook não existe em `customers`. | `[09:32]` (proposto) |
| `WEBHOOK_INVALID_STATUS_FILTER` | `400` | `BadRequestError` | Lista `events` vazia ou contém valor fora do enum `OrderStatus`. | `[09:33]` (proposto) |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | `404` | `AppError` (status `404`) | Registro da DLQ inexistente no `POST /api/v1/admin/webhooks/dead-letter/:id/replay`. | `[09:18]`, `[09:35]` (proposto) |
| `WEBHOOK_DELIVERY_FAILED` | interno (worker) | Log / `lastError` | Falha de rede, TLS ou HTTP não-2xx ao disparar para o endpoint do cliente (não retorna HTTP ao OMS). | `[09:15]`, `[09:42]` (proposto) |
| `WEBHOOK_DELIVERY_TIMEOUT` | interno (worker) | Log / `lastError` | Endpoint do cliente não respondeu dentro de 10 segundos (`AbortSignal.timeout(10_000)`). | `[09:42]` (proposto) |
| `WEBHOOK_ROTATION_IN_PROGRESS` | `409` (opcional) | `ConflictError` | Tentativa de iniciar nova rotação enquanto há uma janela de *grace period* de 24h ativa (a confirmar na revisão da Sofia). | `[09:21]–[09:22]` (proposto) |
| `WEBHOOK_DLQ_ALREADY_REPLAYED` | `409` (opcional) | `ConflictError` | Tentativa de replay em registro da DLQ já reprocessado (caso se opte por bloquear duplo replay acidental). | `[09:18]`, `[09:35]` (proposto) |

> **Nota de herança:** em `src/shared/errors/http-errors.ts`, `NotFoundError` fixa o código `'NOT_FOUND'` sem aceitar `code` customizado; por isso, erros `404` com prefixo `WEBHOOK_*` devem estender diretamente `AppError(message, 404, 'WEBHOOK_...')`. Erros transversais de autenticação/autorização (`UNAUTHORIZED` 401 e `FORBIDDEN` 403) e validação genérica Zod (`VALIDATION_ERROR` 400) reutilizam diretamente os códigos existentes em `src/shared/errors/http-errors.ts` e `src/middlewares/validate.middleware.ts`.

---

## 7. Estratégias de resiliência (timeouts, retries, backoff, fallback)

| Mecanismo | Configuração / Comportamento | Justificativa / Origem |
|---|---|---|
| **Timeout HTTP** | **10 segundos** via `AbortSignal.timeout(10_000)` no `fetch` nativo do Node 20. | Evita travar o worker em clientes lentos (`[09:42] Diego`). |
| **Retry + Backoff exponencial** | **5 tentativas** com intervalos `1m`, `5m`, `30m`, `2h`, `12h` (~15h totais). | Cobre manutenções planejadas de ~2h sem prender eventos eternamente (`[09:15]–[09:17]`). |
| **Dead Letter Queue (DLQ)** | Tabela separada `webhook_dead_letter` após esgotar 5 retries. | Isola falhas permanentes para diagnóstico e replay manual (`[09:18] Diego`). |
| **Fallback** | Replay manual via `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (role `ADMIN`). Não há fallback por e-mail na v1. | E-mail explicitamente adiado (`[09:37]–[09:38]`). |
| **Atomicidade transacional** | Inserção na outbox na mesma transação Prisma de `changeStatus`. | Elimina perda de evento ou estado inconsistente (`[09:06]`, `[09:40]–[09:41]`). |
| **Isolamento de processo e crash recovery** | `src/worker.ts` roda separado de `src/server.ts`, com `PrismaClient` próprio, *graceful shutdown* e recuperação de itens presos em `PROCESSING` após queda abrupta **(proposto)**. | Reinício da API não derruba o worker (`[09:11]`, `[09:30]`) e evita eventos órfãos em `PROCESSING`. |
| **Rate limiting de saída** | Não implementado na v1. | Ponto em aberto: observar em produção (`[09:38]–[09:39]`). |

---

## 8. Observabilidade (métricas, logs, tracing)

Reutiliza o **Pino** já configurado em `src/shared/logger/index.ts` (`[09:29] Bruno`). Os nomes de métricas abaixo são **(propostos)** para instrumentação operacional:

### Logs estruturados (Pino)
- **Redação obrigatória:** adicionar `'*.secret'`, `'*.previousSecret'` e `'*.headers["x-signature"]'` (ou `'req.headers["x-signature"]'`) em `redactPaths` de `src/shared/logger/index.ts` para impedir vazamento de segredos em logs.
- **Eventos de log esperados:**
  - `webhook_event_enqueued`: `eventId`, `orderId`, `webhookEndpointId`, `fromStatus`, `toStatus`.
  - `webhook_delivery_succeeded`: `eventId`, `webhookEndpointId`, `attempt`, `statusCode`, `durationMs`.
  - `webhook_delivery_failed`: `eventId`, `webhookEndpointId`, `attempt`, `statusCode`, `durationMs`, `errorCode`, `nextAttemptAt`.
  - `webhook_moved_to_dlq`: `eventId`, `webhookEndpointId`, `orderId`, `attempts`, `failureReason`.
  - `webhook_dlq_replayed` (**auditoria**): `deadLetterId`, `eventId`, `replayedById`, `requestId` (`[09:36] Sofia`).
  - `webhook_secret_rotated`: `webhookEndpointId`, `rotatedById`, `previousSecretExpiresAt` (sem logar o valor da secret).
  - `webhook_worker_started` / `webhook_worker_shutdown`: ciclo de vida do processo `src/worker.ts`.

### Métricas **(propostas)**
- `webhook_outbox_pending_count` (gauge): profundidade da fila pendente.
- `webhook_delivery_total` (counter por `status`: `success`/`failed` e `http_status`).
- `webhook_delivery_duration_ms` (histogram): latência HTTP do endpoint do cliente.
- `webhook_end_to_end_latency_ms` (histogram): tempo entre `webhook_outbox.createdAt` e confirmação `2xx` (monitoramento direto do SLA `< 10s`).
- `webhook_dlq_total` (counter) e `webhook_dlq_size` (gauge): acompanhamento de falhas permanentes.

### Tracing e correlação
- Reutilizar `X-Request-Id` (`req.id`) gerado por `src/middlewares/request-logger.middleware.ts` nas rotas HTTP (CRUD e replay).
- Propagar `event_id` (UUID da outbox) e `order_id` nos logs de criação, em cada tentativa do worker, em `webhook_deliveries` e na `webhook_dead_letter`, permitindo rastrear a jornada completa de um evento da requisição de mudança de status até a entrega ou replay.
- Caso o projeto adote OpenTelemetry futuramente, o span da transação em `changeStatus` poderá correlacionar `order_id`/`event_id` com o span de envio no worker.

---

## 9. Integração com o sistema existente

Abaixo estão os arquivos reais do repositório e exatamente como o módulo de webhooks se integra com cada um:

| Arquivo existente | Papel atual | Como o módulo de webhooks se integra |
|---|---|---|
| `src/modules/orders/order.service.ts` | Contém `OrderService.changeStatus(id, input, userId)`, `type TxClient = Prisma.TransactionClient` e a transação `$transaction` que atualiza pedido, histórico e estoque. | Dentro da mesma `this.prisma.$transaction(async (tx) => ...)`, logo após criar o `orderStatusHistory`, invoca a função pura `publishWebhookEvent(tx, refreshed, from, to)` (sem injetar `WebhookRepository` no `OrderService`). Se a inserção na outbox falhar ou exceder 64KB, a transação sofre rollback (`[09:40]–[09:41]`). |
| `src/modules/orders/order.status.ts` | Define `canTransition`, `shouldDebitStock` e `shouldReplenishStock` sobre `OrderStatus`. | O módulo de webhooks reutiliza o enum `OrderStatus` do Prisma na validação Zod do campo `events` e respeita exclusivamente transições aprovadas por `canTransition` (só publica evento quando a mudança efetivamente ocorre). |
| `src/routes/index.ts` | Centraliza `Controllers` e `buildApiRouter(controllers)` com `/auth`, `/users`, `/customers`, `/products`, `/orders`. | Adiciona `webhooks: WebhookController` ao tipo `Controllers` e monta `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))` e `router.use('/admin/webhooks', buildWebhookAdminRouter(controllers.webhooks))`. |
| `src/app.ts` | Instancia repositórios/services/controllers em `buildControllers(prisma)` e registra `/api/v1`. | Instancia `WebhookRepository`, `WebhookService` e `WebhookController` em `buildControllers(prisma)`, mantendo o mesmo padrão de injeção de dependência dos demais módulos. |
| `src/server.ts` | Entry-point da API HTTP com `bootstrap()` e handlers `SIGINT`/`SIGTERM` para *graceful shutdown*. | Serve de molde estrutural para o novo entry-point **`src/worker.ts`**, que executa o loop de polling em processo separado (`npm run worker`) (`[09:11]`, `[09:28]`). |
| `src/config/database.ts` | Exporta `createPrismaClient()` e singleton `prisma`. | O worker importa `createPrismaClient()` para criar uma **instância dedicada de `PrismaClient`** no seu processo Node.js, usando a mesma `DATABASE_URL` (`[09:29]–[09:30]`). |
| `src/config/env.ts` | Valida variáveis de ambiente com `envSchema` (Zod). | Pode receber variáveis opcionais com defaults para o worker (ex.: `WEBHOOK_POLL_INTERVAL_MS=2000`, `WEBHOOK_HTTP_TIMEOUT_MS=10000`, `WEBHOOK_BATCH_SIZE=20`, `WEBHOOK_MAX_PAYLOAD_BYTES=65536`) **(proposto)**. |
| `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | Definem `AppError` e subclasses (`NotFoundError`, `BadRequestError`, `ConflictError`, `UnprocessableEntityError`, `InvalidStatusTransitionError`, `InsufficientStockError`). | Novas classes de erro de webhook estendem `AppError` / subclasses existentes usando códigos com prefixo `WEBHOOK_` (`[09:28]–[09:29]`). |
| `src/middlewares/error.middleware.ts` | Trata `AppError`, `ZodError` e erros Prisma (`P2002`, `P2025`) de forma centralizada. | Captura automaticamente os erros do módulo `src/modules/webhooks/` sem exigir alterações estruturais no middleware (`[09:29] Bruno`). |
| `src/middlewares/auth.middleware.ts` | Exporta `authenticate` e `requireRole(...roles)`. | `authenticate` protege todo o router de webhooks; `requireRole('ADMIN')` (mesmo padrão de `src/modules/users/user.routes.ts`) protege exclusivamente `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (`[09:36]`). |
| `src/middlewares/validate.middleware.ts` | Middleware `validate({ body, query, params })` baseado em Zod. | Valida UUIDs, URLs `https://`, enum `OrderStatus` em `events` e paginação em todas as rotas de webhooks. |
| `src/shared/logger/index.ts` | Configura logger Pino com `redactPaths` e `service: 'order-management-api'`. | Reutilizado tanto na API quanto no worker (incluindo log de auditoria no replay). Recebe novos caminhos em `redactPaths` para redigir `secret`, `previousSecret` e assinatura HMAC (`[09:29]`). |
| `src/shared/http/response.ts` | Exporta `paginated(...)` e `PaginatedResponse<T>`. | Reutilizado em `GET /api/v1/webhooks` e `GET /api/v1/webhooks/:id/deliveries`. |
| `prisma/schema.prisma` | Define `Customer`, `User`, `Order`, `OrderStatusHistory`, `OrderStatus`, `UserRole` com PK UUID `@db.Char(36)`. | Recebe os novos modelos `WebhookEndpoint`, `WebhookOutbox`, `WebhookDelivery`, `WebhookDeadLetter` e o enum de status da outbox, além das relações inversas em `Customer` e `User`. |
| `package.json` | Define scripts `dev`, `build`, `start`, `test`, etc. | Adiciona script `"worker": "tsx --env-file=.env src/worker.ts"` (e equivalente compilado se desejado) (`[09:11] Larissa`). |

### Resumo das novas tabelas referenciadas neste documento
Todas seguem PK UUID (`@id @default(uuid()) @db.Char(36)`) e `@@map` em *snake_case*, conforme `prisma/schema.prisma` (`[09:51] Larissa`):
- **`webhook_endpoints` (`WebhookEndpoint`, proposto):** `id`, `customerId` (FK `customers.id`), `url` (HTTPS), `secret`, `previousSecret?`, `previousSecretExpiresAt?` (+24h), `events` (`Json` de `OrderStatus`), `active` (`Boolean`), `createdAt`, `updatedAt`. Índice `[customerId, active]`.
- **`webhook_outbox` (`WebhookOutbox`):** `id` (UUID = `event_id`/`X-Event-Id`), `webhookEndpointId` (FK), `orderId`, `eventType`, `payload` (`Json`, snapshot na inserção), `status` (`PENDING`, `PROCESSING`, `FAILED`, `DELIVERED` — `[09:08] Diego`), `attempts`, `nextAttemptAt`, `lastError?`, `createdAt`, `updatedAt`. Índices `[status, nextAttemptAt, createdAt]` e `[createdAt]`.
- **`webhook_deliveries` (`WebhookDelivery`, proposto):** histórico das tentativas para `GET /api/v1/webhooks/:id/deliveries` (`id`, `outboxId`, `webhookEndpointId` FK, `eventId`, `attempt`, `success`, `requestPayload`, `responseStatus?`, `responseBody?`, `durationMs`, `errorMessage?`, `createdAt`).
- **`webhook_dead_letter` (`WebhookDeadLetter`):** falhas permanentes pós-5 retries (`id`, `originalOutboxId`, `webhookEndpointId` FK, `eventId`, `orderId`, `payload`, `failureReason`, `attempts`, `failedAt`, `replayedAt?`, `replayedById?` FK `users.id` — `[09:18] Diego`).

### Estrutura de arquivos proposta para o novo módulo
```text
src/
├── worker.ts                                 # Novo entry-point do processo worker
└── modules/
    └── webhooks/
        ├── webhook.controller.ts             # Handlers HTTP (CRUD, rotate-secret, deliveries, replay)
        ├── webhook.service.ts                # Regras de negócio, geração/rotação de secret, replay
        ├── webhook.repository.ts             # Queries Prisma (endpoints, outbox, deliveries, DLQ)
        ├── webhook.routes.ts                 # Routers /webhooks e /admin/webhooks
        ├── webhook.schemas.ts                # Schemas Zod (https obrigatório, OrderStatus, paginação)
        ├── webhook.publisher.ts              # Função pura publishWebhookEvent(tx, order, from, to)
        ├── webhook.signer.ts                 # Assinatura HMAC-SHA256 e validação de tamanho (64KB)
        ├── webhook.worker.ts                 # Loop de polling (2s), envio HTTP (10s), retry e DLQ
        └── webhook.errors.ts                 # Subclasses de AppError com prefixo WEBHOOK_
```

---

## 10. Dependências e compatibilidade

- **Runtime e libs existentes (`package.json`):** Node `>=20` (`type: "module"`) já fornece nativamente `node:crypto` (HMAC-SHA256 e geração segura de secret via `randomBytes`) e `fetch` + `AbortSignal.timeout`. Não é necessário adicionar novas dependências externas de fila, HTTP ou criptografia.
- **Reuso de dependências instaladas:** `@prisma/client` `5.22.0`, `express` `4.21.1`, `zod` `3.23.8`, `pino` `9.5.0`, `uuid` `11.0.3`, `vitest` `2.1.4` + `supertest` `7.0.0`.
- **Retrocompatibilidade:** endpoints existentes (`/api/v1/orders`, `/customers`, `/products`, `/users`, `/auth`) **não mudam contrato de request/response**. Caso um cliente não possua webhooks ativos cadastrados, `changeStatus` apenas verifica a ausência de assinaturas e conclui sem gravar na outbox.
- **Migração de banco:** exige apenas migração aditiva Prisma (`CREATE TABLE` e índices), sem alterar ou remover colunas das tabelas existentes.

---

## 11. Critérios de aceite técnicos

- [ ] Transição válida em `PATCH /api/v1/orders/:id/status` grava evento em `webhook_outbox` na mesma transação quando há webhook ativo inscrito no novo `toStatus`, e **não** grava quando não há inscrição para aquele status.
- [ ] Falha simulada na inserção da outbox (incluindo payload > 64KB) realiza rollback integral de `orders.status`, `order_status_history` e `products.stockQuantity`.
- [ ] Payload salvo na `webhook_outbox` é um snapshot imutável (alterações posteriores no pedido não mudam reenvios/replays) e não contém `items`.
- [ ] Worker roda via `src/worker.ts` / `npm run worker` em processo separado com `PrismaClient` próprio e entrega eventos pendentes em polling de 2s.
- [ ] Requisição *outbound* envia `Content-Type`, `X-Event-Id`, `X-Signature` (HMAC-SHA256 válido), `X-Timestamp` e `X-Webhook-Id`, respeitando timeout de 10s.
- [ ] `POST /api/v1/webhooks` rejeita URLs `http://` com `WEBHOOK_INVALID_URL` (`400`) e devolve `secret` apenas na criação.
- [ ] `GET /api/v1/webhooks` nunca expõe `secret` nem `previousSecret`.
- [ ] Rotação de *secret* mantém a *secret* anterior válida por 24 horas e a expira após esse período.
- [ ] Falhas consecutivas executam exatamente 5 retries com backoff `1m`, `5m`, `30m`, `2h`, `12h` e, ao esgotar, movem o registro para `webhook_dead_letter`.
- [ ] `GET /api/v1/webhooks/:id/deliveries` retorna até as últimas 100 entregas com status, payload, resposta e `durationMs`.
- [ ] `POST /api/v1/admin/webhooks/dead-letter/:id/replay` retorna `403 FORBIDDEN` para `OPERATOR`, `202` para `ADMIN`, reenfileira na outbox com o mesmo `event_id` e grava log de auditoria com `userId`.
- [ ] Revisão de segurança de 2 dias úteis da Sofia concluída antes do deploy em produção.

---

## 12. Riscos e mitigação

| Risco | Impacto | Probabilidade | Mitigação |
|---|---|---|---|
| **Transação de `changeStatus` mais lenta por consulta/inserção extra** | Médio | Baixa | Índice `[customerId, active]` em `webhook_endpoints`, payload enxuto sem `items` e validação em testes de carga. |
| **Crescimento contínuo de `webhook_outbox` e `webhook_deliveries`** | Médio | Média | Índices em `[status, nextAttemptAt, createdAt]` e `[createdAt]`, truncamento de `responseBody` salvo e definição futura de rotina de expurgo (ex.: >30 dias). |
| **Vazamento de *secret* em logs ou respostas HTTP** | Alto | Baixa | Redação explícita no Pino (`redactPaths`), omissão de `secret` em listagens, *secret* isolada por endpoint e rotação com 24h. |
| **Perda de ordenação por `order_id` em retries ou futura escala horizontal** | Baixo/Médio | Média | Topologia *single-worker* na v1, documentação clara da limitação e envio de `timestamp` no payload para que o cliente compare transições. |
| **Duplicidade de entrega (*at-least-once*) não tratada pelo cliente** | Médio | Média | `X-Event-Id` consistente em retries/replays e destaque explícito no portal de desenvolvedor (`[09:26] Marcos`). |
| **Inconsistência na validação HMAC durante o *grace period* de 24h** | Alto | Baixa | Revisão obrigatória de 2 dias úteis da Sofia antes do deploy cobrindo geração de *secret* e assinatura (`[09:46]`). |

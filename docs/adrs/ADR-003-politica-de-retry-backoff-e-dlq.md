# ADR-003: Política de Retry com Backoff Exponencial e DLQ em Tabela Separada

## Status

Aceito

- **Data:** Reunião técnica de quinta-feira (ver `TRANSCRICAO.md`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM), Sofia (Segurança)
- **Origem:** `TRANSCRICAO.md` (`[09:14]`–`[09:19]`, `[09:35]`–`[09:36]`, `[09:42]`) e código existente (`src/middlewares/auth.middleware.ts`)

## Contexto

Endpoints de webhook externos estão sujeitos a indisponibilidades temporárias, manutenções planejadas (já houve cliente com janela de 2 horas de manutenção — `[09:16] Diego`) e respostas lentas (acima do timeout de 10 segundos definido em `[09:42] Diego`). Sem uma política clara de retentativas e descarte controlado, o sistema poderia tanto perder eventos em falhas breves quanto manter eventos presos eternamente tentando entregar para um endpoint desativado.

## Decisão

1. **Limite de tentativas:** realizar até **5 tentativas de retry** com backoff exponencial após a falha inicial (`[09:15] Diego`, `[09:17] Larissa`).
2. **Progressão de backoff:** intervalos de **`1 min`, `5 min`, `30 min`, `2 h`, `12 h`** (janela total de quase **15 horas** entre a primeira falha e a última tentativa) (`[09:17] Diego`, `[09:17] Larissa`).
3. **DLQ em tabela separada (`webhook_dead_letter`):** após esgotar as tentativas, o evento é considerado falha permanente e movido para a tabela `webhook_dead_letter`, contendo o payload, motivo da falha e timestamp (`[09:18] Diego`).
4. **Replay manual restrito:** expor endpoint administrativo `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (referenciado de forma abreviada na reunião como `POST /admin/webhooks/dead-letter/:id/replay`) que recoloca o evento na `webhook_outbox` como pendente (`[09:18] Diego`, `[09:35] Diego`). O endpoint exige role **`ADMIN`** via middleware existente `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`) e deve registrar em log de auditoria quem solicitou o replay (`[09:36] Sofia`, `[09:36] Larissa`).

## Alternativas Consideradas

### 1. Retry indefinido com backoff
- **Prós:** Nunca desiste de entregar um evento automaticamente.
- **Contras:** Eventos de clientes que abandonaram ou desativaram o endpoint ficam pendurados permanentemente, poluindo a outbox e consumindo recursos indefinidamente.
- **Motivo do descarte:** Risco operacional de acúmulo permanente (`[09:15] Diego`).

### 2. Limite de 3 tentativas (mais agressivo)
- **Prós:** Falha rápido e libera a outbox mais cedo.
- **Contras:** Em cerca de 30 minutos as tentativas se esgotariam, descartando eventos durante janelas reais de manutenção planejada (como 2 horas).
- **Motivo do descarte:** Insuficiente para cenários já vivenciados pelos clientes (`[09:16] Diego`).

### 3. Manter eventos falhos na própria `webhook_outbox` com status `failed`
- **Prós:** Uma tabela a menos no schema Prisma.
- **Contras:** Mistura eventos ativos e mortos na mesma tabela, degradando a limpeza lógica da leitura da outbox principal e dificultando auditoria/reprocessamento isolado.
- **Motivo do descarte:** Tabela dedicada `webhook_dead_letter` mantém a outbox limpa e serve como evidência para debug e replay (`[09:18] Diego`).

## Consequências

### Positivas
- **Resiliência a indisponibilidades reais:** a janela de ~15 horas cobre manutenções planejadas e instabilidades prolongadas do cliente (`[09:17] Marcos`).
- **Outbox principal enxuta:** eventos em falha definitiva saem do caminho crítico de polling do worker.
- **Recuperabilidade e auditoria:** `webhook_dead_letter` preserva payload e motivo da falha, com replay controlado exclusivamente por usuários `ADMIN` e auditado em log.

### Negativas
- **Intervenção manual após 15h:** se o cliente permanecer indisponível além da janela, o reenvio depende de ação humana via endpoint admin.
- **Ausência de alerta automático inicial:** notificação por e-mail ao cliente após falhas consecutivas (ex.: 3 falhas) ficou explicitamente fora de escopo desta fase (`[09:37] Larissa`).
- **Mais uma tabela e endpoint para manter:** demanda schema Prisma adicional, migração e testes de permissão/replay.

### Trade-off explícito
Aceitamos o custo de uma tabela separada (`webhook_dead_letter`) e o eventual trabalho manual de replay após ~15h para **evitar perda silenciosa de eventos durante manutenções** sem **sobrecarregar a outbox com retries infinitos**.

## Referências

- `TRANSCRICAO.md`: `[09:14]–[09:19]`, `[09:35]–[09:37]`, `[09:42]`
- `src/middlewares/auth.middleware.ts`: `authenticate` e `requireRole('ADMIN')`
- `src/modules/users/user.routes.ts`: exemplo existente de uso de `requireRole('ADMIN')`
- [ADR-001: Padrão Outbox no MySQL](ADR-001-padrao-outbox-no-mysql.md)
- [ADR-005: Entrega At-Least-Once com X-Event-Id](ADR-005-entrega-at-least-once-com-event-id.md)

# PRD — Product Requirement Document: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
|---|---|
| **Produto / Feature** | Sistema de Webhooks *Outbound* de Notificação de Pedidos |
| **Versão** | 1.0 |
| **Status** | Em revisão (alinhamento com o time antes do início do desenvolvimento) |
| **Stakeholders** | Marcos (PM), Larissa (Tech Lead), Bruno (Engenharia — Pedidos), Diego (Engenharia — Plataforma), Sofia (Segurança) |
| **Prazo alvo / Estimativa** | Fim de novembro / fim do trimestre — **3 sprints**, incluindo 2 dias úteis de revisão de segurança antes do deploy (`[09:00]`, `[09:45]–[09:47]`) |
| **Documentos relacionados** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/) |

> **Nota de fronteira:** Este documento define o **porquê** e o **quê** sob a ótica de produto e negócio. Decisões arquiteturais isoladas estão em `docs/adrs/`, a proposta e alternativas em revisão estão em [docs/RFC.md](RFC.md) e os contratos HTTP, schemas, índices e detalhes de implementação estão em [docs/FDD.md](FDD.md). Os caminhos de rota citados neste PRD seguem a forma abreviada da `TRANSCRICAO.md`; na aplicação, todas as rotas ficam sob o prefixo `/api/v1` (ver [docs/FDD.md](FDD.md)).

---

## 1. Resumo e Contexto da Feature

O Order Management System (OMS) gerencia o ciclo de vida completo de pedidos (`PENDING` → `PAID` → `PROCESSING` → `SHIPPED` → `DELIVERED` / `CANCELLED`, conforme `prisma/schema.prisma` e `src/modules/orders/order.status.ts`), mas não possui qualquer mecanismo de notificação externa, fila ou evento.

Esta feature introduz um subsistema de **webhooks *outbound*** para notificar sistemas de clientes B2B automaticamente, em menos de 10 segundos (`[09:02] Marcos`), sempre que o status de um pedido mudar. A solução também oferece APIs para configuração de endpoints, filtro por status, rotação de *secret*, histórico de entregas e reprocessamento administrativo de falhas permanentes.

---

## 2. Problema e Motivação

Três clientes B2B — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — solicitaram formalmente notificações em tempo real sobre mudanças de status dos seus pedidos (`[09:00] Marcos`).

Atualmente:
- Os clientes precisam consultar `GET /orders` repetidamente (*polling*) para descobrir atualizações, tornando a integração lenta e custosa para eles (`[09:00] Marcos`).
- O processo manual ou por *polling* deixa atualizações "penduradas" do ponto de vista operacional dos clientes (`[09:02] Marcos`).
- Existe **risco comercial imediato de churn**: a Atlas Comercial sinalizou que pode migrar para um concorrente caso a funcionalidade não seja entregue até o fim do prazo comercial (`[09:00] Marcos`).

---

## 3. Público-Alvo e Cenários de Uso

### Público-alvo
1. **Clientes B2B integrados à API (Atlas Comercial, MaxDistribuição, Nova Cargo):** consumidores finais das notificações, que operam sistemas próprios capazes de receber requisições HTTPS autenticadas e deduplicar eventos (`[09:00]`, `[09:20]`, `[09:25]`).
2. **Usuários autenticados que representam clientes / operadores:** responsáveis por cadastrar, editar, remover, rotacionar *secrets* e inspecionar entregas dos webhooks via API usando JWT do OMS (`[09:31]–[09:34]`).
3. **Administradores internos (`ADMIN`):** responsáveis pela operação e recuperação de falhas permanentes por meio do replay manual da Dead Letter Queue (DLQ) (`[09:35]–[09:36]`).

### Cenários de uso principais
- **Cenário 1 — Notificação automática de status:** um pedido da Atlas Comercial muda de `PAID` para `PROCESSING`. O sistema envia um `POST` HTTPS assinado para o endpoint configurado da Atlas em menos de 10 segundos, permitindo que ela atualize seu sistema sem consultar `GET /orders` (`[09:00]`, `[09:02]`, `[09:12]`).
- **Cenário 2 — Filtro seletivo de eventos:** um cliente cadastra um webhook interessado apenas em `SHIPPED` e `DELIVERED`. Mudanças para outros status não geram tráfego nem registros desnecessários na fila (`[09:33]–[09:34]`).
- **Cenário 3 — Indisponibilidade temporária do cliente:** um cliente entra em manutenção planejada de 2 horas. As entregas falham temporariamente, sofrem retries espaçados (cobrindo quase 15h) e são entregues quando o endpoint retorna (`[09:15]–[09:17]`).
- **Cenário 4 — Recuperação manual pós-falha permanente:** após esgotar as 5 tentativas, o evento vai para a DLQ. Com o problema corrigido no lado do cliente, um usuário `ADMIN` consulta o caso e dispara o replay manual, com registro de auditoria (`[09:18]–[09:19]`, `[09:35]–[09:36]`).
- **Cenário 5 — Diagnóstico de integração:** um integrador suspeita de falha ou demora na entrega e consulta as últimas 100 tentativas do seu webhook para ver status, payload, resposta e tempo de resposta (`[09:34] Marcos`).
- **Cenário 6 — Rotação de *secret* após suspeita de vazamento:** um cliente solicita nova *secret* pela API e tem 24 horas para atualizar seus sistemas antes que a *secret* anterior deixe de valer (`[09:21]–[09:22]`).

---

## 4. Objetivos e Métricas de Sucesso

| Objetivo | Métrica | Meta quantitativa / Critério | Origem |
|---|---|---|---|
| **Entrega em "tempo real" percebido** | Tempo entre a mudança de status do pedido e o disparo da notificação | **< 10 segundos** (espera de polling de até **2s** no pior caso até a coleta; timeout HTTP de **10s**) | `[09:02] Marcos`, `[09:10] Larissa`, `[09:42] Diego` |
| **Entrega no prazo comercial e retenção B2B** | Conclusão da feature e disponibilidade para os 3 clientes demandantes | Entrega em **3 sprints** (incluindo **2 dias úteis** de revisão de segurança), viabilizando o prazo de fim de novembro / fim do trimestre e mitigando o churn da Atlas Comercial | `[09:00] Marcos`, `[09:45]–[09:47]` |
| **Eliminação de *polling* contínuo** | Uso de `GET /orders` pelos clientes integrados (Atlas, MaxDistribuição, Nova Cargo) | Substituição do fluxo de consulta periódica por notificações *outbound* após adoção pelos **3 clientes** | `[09:00] Marcos` |
| **Tolerância a indisponibilidade transitória** | Janela de retry antes de considerar falha permanente | **5 tentativas de retry** após a falha inicial ao longo de **~15 horas** (`1m`, `5m`, `30m`, `2h`, `12h`), cobrindo manutenções planejadas de ~2h | `[09:15]–[09:17] Diego` |
| **Autonomia de diagnóstico pelo cliente** | Profundidade do histórico de entregas consultável via API | Últimas **100 entregas** por webhook com status, payload, resposta e tempo de resposta | `[09:34] Marcos` |
| **Rotação segura de credenciais** | Janela de convivência entre *secret* antiga e nova | **24 horas** de *grace period* antes da invalidação da *secret* anterior | `[09:21]–[09:22] Sofia` |

---

## 5. Escopo

### Incluso nesta entrega
- Webhooks **outbound** (OMS → endpoint HTTPS do cliente) disparados em mudanças de status de pedidos (`[09:02]–[09:03]`, `[09:40]`).
- CRUD autenticado de configuração de webhooks por `customer_id` (`POST`, `GET`, `PATCH`, `DELETE`), com estado ativo/inativo e filtro de eventos por lista de `OrderStatus` (`[09:21]`, `[09:31]–[09:34]`).
- Geração automática de *secret* única por endpoint e rotação com *grace period* de 24 horas (`[09:21]–[09:22]`, `[09:31]`).
- Assinatura `HMAC-SHA256` sobre o corpo da requisição, obrigatoriedade de TLS (`https://`) e limite máximo de payload de **64KB** (`[09:20]`, `[09:23]–[09:24]`).
- Garantia de entrega ***at-least-once*** com `X-Event-Id`, headers `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`, além de snapshot enxuto sem `items` (`[09:24]–[09:26]`, `[09:43]–[09:45]`, `[09:51]–[09:52]`).
- Histórico das últimas **100 entregas** por webhook (`GET /webhooks/:id/deliveries`) (`[09:34]`).
- Persistência atômica via padrão Outbox no MySQL, worker isolado em polling de **2 segundos**, retry exponencial (5 tentativas) e tabela de DLQ separada (`[09:06]–[09:11]`, `[09:15]–[09:18]`).
- Replay manual de eventos da DLQ via endpoint restrito a `ADMIN` com auditoria (`[09:18]–[09:19]`, `[09:35]–[09:36]`).
- Documentação para clientes no portal de desenvolvedor destacando deduplicação por `X-Event-Id` e uso via API (`[09:26]`, `[09:40] Marcos`).

### Fora de escopo (descartado ou adiado na reunião)
- **Webhooks *inbound* (clientes enviando eventos ao OMS):** explicitamente excluído — o escopo cobre apenas saída de notificações (`[09:02]–[09:03] Marcos/Sofia`).
- **Notificação por e-mail em caso de falhas consecutivas (ex.: 3 falhas seguidas):** explicitamente adiado para fase futura, após medir o impacto real (`[09:37]–[09:38] Larissa/Marcos`).
- **Dashboard visual / painel frontend para clientes:** fora de escopo; esta entrega oferece apenas endpoints de API, sendo o painel um projeto separado do time de frontend (`[09:39]–[09:40] Larissa/Marcos`).
- **Arquivamento / expurgo automático de eventos entregues na outbox (ex.: após 30 dias):** mencionado como manutenção futura, fora do escopo desta feature (`[09:08] Diego`).
- **Rate limiting de envio por cliente:** não incluído nesta fase; a equipe decidiu *observar e decidir depois* caso vire problema (`[09:38]–[09:39] Diego/Larissa`).
- **Garantia de ordenação global ou suporte a múltiplos workers em paralelo:** documentado como limitação conhecida; apenas ordenação implícita por `order_id` com worker único (`[09:12]–[09:14] Diego/Larissa/Marcos`).
- **Endurecimento de RBAC para o CRUD de configuração de webhooks:** na v1 qualquer usuário autenticado pode gerenciar configurações; restrições adicionais ficaram para depois (`[09:36]–[09:37] Sofia/Marcos`).
- **Envio da lista de `items` do pedido no payload:** excluído para manter o payload enxuto; clientes interessados em detalhes devem consultar `GET /orders/:id` (`[09:43]–[09:44] Diego/Bruno`).

---

## 6. Requisitos Funcionais

| ID | Requisito | Origem |
|---|---|---|
| **RF-01** | **Cadastrar webhook:** o usuário autenticado deve poder cadastrar um webhook (`POST`) informando `url`, estado ativo (`active`) e lista de status de interesse; o sistema gera automaticamente uma *secret* única e a devolve na criação. | `[09:21] Bruno`, `[09:31] Marcos`, `[09:33]` |
| **RF-02** | **Vincular webhook a cliente explícito:** o cadastro e a listagem devem aceitar `customer_id` informado na requisição (body ou path), sem inferir do JWT, já que o token atual pertence ao usuário operador do OMS. | `[09:32] Bruno/Marcos/Larissa` |
| **RF-03** | **Gerenciar webhooks existentes:** o sistema deve permitir listar (`GET`), editar (`PATCH`, incluindo ativar/desativar) e remover (`DELETE`) webhooks cadastrados para um cliente. | `[09:21] Bruno`, `[09:33] Bruno` |
| **RF-04** | **Filtrar eventos por status na inserção:** cada webhook pode escolher quais status do pedido deseja receber (ex.: `SHIPPED`, `DELIVERED`). A filtragem ocorre na inserção da outbox — se nenhum webhook ativo do cliente assinar o status, nenhum evento é gravado. | `[09:33]–[09:34] Marcos/Bruno/Diego` |
| **RF-05** | **Disparo automático e atômico na mudança de status:** toda transição válida em `OrderService.changeStatus` deve registrar os eventos correspondentes na `webhook_outbox` dentro da mesma transação SQL; em caso de falha na inserção, a transação sofre rollback completo. | `[09:06] Diego`, `[09:40]–[09:41] Bruno/Diego` |
| **RF-06** | **Snapshot imutável e enxuto do payload:** o evento salvo na outbox deve conter o payload já renderizado no momento da transição (`event_id`, `event_type`, `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents`), sem lista de `items`. | `[09:43] Diego`, `[09:51]–[09:52] Larissa/Bruno/Diego` |
| **RF-07** | **Envio de headers de identificação e segurança:** toda requisição *outbound* deve enviar `Content-Type: application/json`, `X-Event-Id` (UUID do evento), `X-Signature` (`HMAC-SHA256`), `X-Timestamp` e `X-Webhook-Id`. | `[09:20]`, `[09:25]`, `[09:44]–[09:45]` |
| **RF-08** | **Rotacionar *secret* com *grace period*:** o cliente deve poder solicitar a geração de uma nova *secret* pela API; a *secret* anterior permanece válida em paralelo por **24 horas** para permitir migração sem indisponibilidade, expirando após esse prazo. | `[09:21]–[09:22] Sofia` |
| **RF-09** | **Consultar histórico de entregas:** o sistema deve disponibilizar `GET /webhooks/:id/deliveries` retornando até as **últimas 100 entregas**, incluindo sucesso/falha, payload, resposta e tempo de resposta. | `[09:34] Marcos` |
| **RF-10** | **Retry com backoff exponencial e DLQ:** em caso de falha de entrega (incluindo timeout de 10s), o worker deve executar até **5 tentativas de retry** após a falha inicial com backoff de `1m`, `5m`, `30m`, `2h` e `12h`. Esgotadas as tentativas, o evento é movido para a tabela `webhook_dead_letter` com payload, motivo da falha e timestamp. | `[09:15]–[09:18] Diego`, `[09:42] Diego` |
| **RF-11** | **Replay manual de eventos na DLQ:** o sistema deve expor um endpoint administrativo (`POST /admin/webhooks/dead-letter/:id/replay`) para recolocar um evento falhado na outbox como pendente. | `[09:18]–[09:19]`, `[09:35] Diego` |
| **RF-12** | **Controle de acesso e auditoria:** operações CRUD de webhook aceitam qualquer usuário autenticado na v1; o replay manual da DLQ exige exclusivamente role `ADMIN` (reaproveitando `requireRole` em `src/middlewares/auth.middleware.ts`) e deve registrar em log quem executou o replay. | `[09:35]–[09:37] Larissa/Sofia/Marcos` |

---

## 7. Requisitos Não Funcionais

| Categoria | Requisito | Origem |
|---|---|---|
| **Latência** | Entrega abaixo de **10 segundos**; worker executa polling a cada **2 segundos** (latência mínima adicional de até 2s no pior caso). | `[09:02] Marcos`, `[09:09]–[09:10] Diego/Larissa` |
| **Timeout HTTP** | Cada chamada *outbound* do worker deve ter timeout de **10 segundos**; ausência de resposta é tratada como falha elegível a retry. | `[09:42] Diego/Sofia` |
| **Confiabilidade** | Entrega ***at-least-once*** com `X-Event-Id` único (UUID) gerado na entrada da outbox para deduplicação pelo cliente. | `[09:24]–[09:26] Diego/Larissa` |
| **Consistência transacional** | Atomicidade total entre atualização do pedido, histórico, estoque e registro na `webhook_outbox` na mesma transação MySQL/Prisma. | `[09:06] Diego`, `[09:40]–[09:41] Bruno/Diego` |
| **Segurança de transporte** | **TLS obrigatório (`https://`)**; URLs `http://` devem ser rejeitadas com erro de validação. | `[09:23] Sofia` |
| **Autenticidade e integridade** | Assinatura **`HMAC-SHA256`** sobre o corpo da requisição, com ***secret* única por endpoint** (proibida *secret* global). | `[09:20]–[09:22] Sofia` |
| **Limite de payload** | Teto máximo de **64KB**; eventos acima desse limite devem gerar erro explícito (sem truncamento). | `[09:23]–[09:24] Sofia/Diego/Larissa` |
| **Isolamento operacional** | O worker deve rodar como **processo separado** da API (`src/worker.ts`, `PrismaClient` próprio), evitando que reinícios da API interrompam o envio de webhooks. | `[09:11]`, `[09:28]–[09:30]` |
| **Ordenação (limitação conhecida)** | Não há garantia de ordenação global; apenas ordenação implícita por `order_id` enquanto houver *single-worker* lendo por `created_at`. | `[09:12]–[09:14] Diego/Larissa` |
| **Padrões e manutenibilidade** | Reuso dos padrões do repositório: módulo `src/modules/webhooks/`, UUIDs como identificadores, `AppError` com prefixo `WEBHOOK_`, Zod, Pino e `errorMiddleware`. | `[09:27]–[09:30]`, `[09:51] Larissa` |

---

## 8. Decisões e Trade-offs Principais

As decisões técnicas fechadas na reunião estão documentadas em detalhe nos ADRs; abaixo, o resumo de impacto para produto e negócio:

- **Outbox no MySQL em vez de envio síncrono ou Redis Streams ([ADR-001](adrs/ADR-001-padrao-outbox-no-mysql.md)):** prioriza confiabilidade transacional e simplicidade operacional sem nova infraestrutura para um time pequeno, aceitando uma leitura/escrita adicional no MySQL existente.
- **Worker separado em polling de 2s em vez de triggers ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md)):** atende à meta de `< 10s` usando apenas recursos nativos do MySQL e isola falhas da API, aceitando atraso base de até 2s e um processo extra para operar.
- **5 retries (~15h) + DLQ separada ([ADR-003](adrs/ADR-003-politica-de-retry-backoff-e-dlq.md)):** protege o cliente durante manutenções planejadas (~2h) sem manter eventos presos indefinidamente, exigindo operação manual (`ADMIN`) para replay após falha permanente.
- **HMAC-SHA256 com *secret* por endpoint e rotação de 24h ([ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md)):** evita que um único vazamento comprometa toda a base e permite rotação sem *downtime*, aumentando o cuidado exigido na validação e na revisão de segurança.
- ***At-least-once* com `X-Event-Id` em vez de *exactly-once* ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-event-id.md)):** adota o padrão de mercado (ex.: Stripe, GitHub) evitando coordenação distribuída complexa, transferindo ao cliente a responsabilidade de deduplicar eventos.
- **Reuso dos padrões existentes ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)), snapshot filtrado na inserção ([ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtragem-na-insercao.md)) e *single-worker* ([ADR-008](adrs/ADR-008-ordenacao-implicita-por-pedido-em-single-worker.md)):** aceleram a entrega dentro das 3 sprints previstas e preservam fidelidade histórica dos eventos, adiando escala horizontal e recursos secundários.

---

## 9. Dependências

- **Padrão do código e banco existentes:** o módulo seguirá a arquitetura e utilitários existentes do repositório (`OrderService.changeStatus` em `src/modules/orders/order.service.ts`, `OrderStatus` em `src/modules/orders/order.status.ts`, `prisma/schema.prisma`, `requireRole('ADMIN')` em `src/middlewares/auth.middleware.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/shared/errors/app-error.ts`, `src/shared/logger/index.ts` e `src/routes/index.ts`). O mapeamento arquivo a arquivo está detalhado em [docs/FDD.md](FDD.md).
- **Aprovação e revisão de segurança:** janela obrigatória de **2 dias úteis** reservada para Sofia revisar geração de *secret*, implementação de HMAC e validações antes do deploy em produção (`[09:46]–[09:47]`).
- **Infraestrutura e operação:** suporte a execução de um segundo processo Node.js (`src/worker.ts`) conectado à mesma `DATABASE_URL` (`[09:11]`, `[09:30]`).
- **Comunicação e documentação externa:** atualização do portal de desenvolvedor por Marcos destacando a semântica *at-least-once* / deduplicação por `X-Event-Id`, integração via API e alinhamento de prazo com a Atlas Comercial (`[09:26]`, `[09:40]`, `[09:47]`, `[09:49]`).
- **Capacidade do cliente:** endpoints dos clientes precisam suportar HTTPS, validar `HMAC-SHA256` e tratar entregas duplicadas (`[09:20]`, `[09:23]–[09:25]`).

---

## 10. Riscos e Mitigação

| Risco | Probabilidade | Impacto | Mitigação | Origem |
|---|---|---|---|---|
| **Churn da Atlas Comercial por atraso na entrega** | Média | Alto | Priorizar escopo enxuto (sem dashboard, e-mail ou rate limiting), seguir cronograma de 3 sprints e confirmar expectativas com o cliente após a reunião. | `[09:00]`, `[09:45]–[09:47]`, `[09:49]` |
| **Cliente não deduplicar eventos (*at-least-once*)** | Média | Médio | Enviar `X-Event-Id` único e consistente em todas as tentativas/replays e documentar com destaque no portal de desenvolvedor. | `[09:24]–[09:26]` |
| **Vazamento de *secret* do endpoint** | Baixa | Alto | *Secret* única por endpoint (evita impacto global), rotação com *grace period* de 24h, TLS obrigatório, redação de credenciais e assinaturas em logs (detalhada em [docs/FDD.md](FDD.md)) e revisão de segurança de 2 dias úteis pela Sofia. | `[09:21]–[09:23]`, `[09:46]` |
| **Degradação da transação de `changeStatus` ou crescimento da tabela outbox** | Baixa / Média | Médio | Filtragem na inserção (não grava sem assinatura ativa), payload enxuto sem `items`, indexação adequada da fila (detalhada em [docs/FDD.md](FDD.md)) e acompanhamento para eventual rotina futura de arquivamento (>30 dias). | `[09:07]–[09:08]`, `[09:34]`, `[09:43]` |
| **Perda de ordenação ao escalar o worker no futuro** | Baixa (v1) / Média (futuro) | Baixo / Médio | Operar em *single-worker* na v1, documentar a limitação e planejar particionamento por `order_id` ou *lock* pessimista caso múltiplos workers sejam necessários. | `[09:12]–[09:14]` |
| **Rajada de disparos sobrecarregando cliente (sem rate limiting)** | Baixa / Média | Baixo / Médio | Monitorar comportamento em produção e implementar rate limiting por cliente caso vire um problema real. | `[09:38]–[09:39]` |
| **Cliente lento travar throughput do worker** | Média | Médio | Timeout HTTP estrito de 10 segundos por envio, marcando a falha para retry com backoff exponencial. | `[09:42]` |

---

## 11. Critérios de Aceitação

- [ ] Usuário autenticado consegue cadastrar (`POST`), listar (`GET`), editar (`PATCH`) e remover (`DELETE`) webhooks especificando `customer_id`, URL `https://` e lista de status desejada.
- [ ] Cadastro com URL `http://` é recusado com erro de validação.
- [ ] Criação do webhook retorna a *secret* gerada automaticamente (`[09:31]`); a não exposição da *secret* em endpoints de listagem/consulta é tratada como derivação de segurança a confirmar na revisão da Sofia (`[09:46]`).
- [ ] Mudança de status em um pedido grava evento na `webhook_outbox` na mesma transação **apenas** se houver webhook ativo do cliente inscrito naquele status; falha na inserção reverte toda a transição (incluindo histórico e estoque).
- [ ] Payload entregue contém o snapshot do momento da transição sem `items`, acompanhado dos headers `Content-Type`, `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id`.
- [ ] Payload acima de 64KB gera erro explícito sem truncamento.
- [ ] Worker em processo separado envia notificações em polling de 2 segundos (atendendo ao alvo `< 10s` em operação normal) e respeita timeout HTTP de 10 segundos.
- [ ] Rotação de *secret* mantém a *secret* anterior válida por 24 horas e a invalida após esse período.
- [ ] Falhas consecutivas passam por exatamente 5 tentativas de retry após a falha inicial (`1m`, `5m`, `30m`, `2h`, `12h`) e, ao esgotar, o evento é movido para `webhook_dead_letter`.
- [ ] `GET /webhooks/:id/deliveries` exibe até as últimas 100 entregas com resultado (sucesso/falha), payload, resposta e tempo de resposta.
- [ ] `POST /admin/webhooks/dead-letter/:id/replay` aceita apenas usuários com role `ADMIN`, recoloca o evento na outbox como pendente e registra auditoria de quem executou o replay.
- [ ] Revisão de segurança de 2 dias úteis da Sofia concluída antes do deploy e documentação do portal de desenvolvedor atualizada por Marcos.

---

## 12. Estratégia de Testes e Validação

A validação aproveitará a suíte já existente no repositório (`vitest` e `supertest`, conforme `package.json`, no mesmo padrão de `tests/orders.test.ts` e `tests/auth.test.ts`):

1. **Testes unitários:**
   - Geração e verificação de assinatura `HMAC-SHA256`, incluindo janela de *grace period* de 24h na rotação de *secret*.
   - Validação de URL HTTPS obrigatória, lista de status e rejeição de payload > 64KB (sem truncamento).
   - Cálculo de progressão do backoff exponencial (`1m`, `5m`, `30m`, `2h`, `12h`) e transição para DLQ após 5 tentativas.
2. **Testes de integração (API + MySQL):**
   - CRUD de webhooks com `customer_id` explícito e filtragem de eventos na inserção da outbox.
   - Atomicidade transacional de `OrderService.changeStatus`: confirmar criação do evento no caminho feliz e rollback integral de pedido, histórico e estoque quando a inserção na outbox falha.
   - Imutabilidade do snapshot do payload quando o pedido é alterado após o registro do evento.
   - Histórico de entregas limitado às últimas 100 tentativas em `GET /webhooks/:id/deliveries`.
   - RBAC e auditoria no replay da DLQ (`OPERATOR` bloqueado, `ADMIN` permitido com log do usuário responsável).
3. **Testes ponta a ponta (worker + receptor HTTP simulado):**
   - Ciclo completo de entrega em processo separado atendendo à latência `< 10s`.
   - Simulação de timeout (> 10s) e erro HTTP validando retries e encaminhamento à `webhook_dead_letter`.
   - Replay manual reprocessando o evento com o mesmo `X-Event-Id`.
4. **Validação de segurança e homologação com clientes:**
   - Revisão técnica de segurança de 2 dias úteis conduzida por Sofia antes do deploy (`[09:46]`).
   - Validação de integração com os clientes demandantes (Atlas Comercial, MaxDistribuição e Nova Cargo), apoiada pela documentação no portal de desenvolvedor (`[09:26]`, `[09:40]`, `[09:49]`).

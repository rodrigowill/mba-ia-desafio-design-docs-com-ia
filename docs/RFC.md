# RFC — Sistema de Webhooks Outbound de Notificação de Pedidos

## Metadados

| Campo | Valor |
|---|---|
| **Autor(a)** | Larissa (Tech Lead) |
| **Status** | Em revisão |
| **Data** | Quinta-feira, pós-reunião técnica (ver `TRANSCRICAO.md`) |
| **Revisores** | Marcos (PM), Bruno (Engenharia — Pedidos), Diego (Engenharia — Plataforma), Sofia (Engenharia — Segurança) |
| **Prazo estimado** | 3 sprints, incluindo 2 dias úteis de revisão de segurança antes do deploy (`[09:46]–[09:47]`) |
| **Escopo** | Notificações *outbound* de mudança de status de pedidos (B2B) |

> **Nota de fronteira:** Este RFC propõe a arquitetura e expõe alternativas descartadas e questões em aberto para revisão da equipe. As decisões fechadas estão isoladas nos ADRs em `docs/adrs/`, e a especificação detalhada de implementação (schemas, contratos HTTP, payloads, matriz de erros e integração arquivo a arquivo) reside em [docs/FDD.md](FDD.md).

---

## Resumo Executivo (TL;DR)

Para eliminar o *polling* contínuo de `GET /orders` pelos clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) e entregar notificações de mudança de status em menos de 10 segundos, propomos um sistema de **webhooks outbound baseado no padrão Transactional Outbox sobre o MySQL existente**, processado por um **worker em processo separado em polling de 2 segundos**.

A entrega segue garantia ***at-least-once*** com `X-Event-Id` para deduplicação pelo cliente, assinatura **HMAC-SHA256** com *secret* única por endpoint (rotacionável com *grace period* de 24h), política de **5 tentativas de retry após a falha inicial com backoff exponencial** (~15h) e **DLQ em tabela separada** com replay manual restrito a `ADMIN`. A solução reutiliza integralmente os padrões do projeto (módulo `src/modules/webhooks/`, `AppError`, Pino, Zod, Prisma) e dispensa nova infraestrutura externa.

---

## Contexto e Problema

Três clientes B2B formalizaram a necessidade de receber notificações em "tempo real" (aceitável abaixo de **10 segundos**) quando o status de seus pedidos muda (`[09:00]–[09:02] Marcos`). Hoje, esses clientes realizam consultas periódicas em `GET /orders`, o que torna a integração lenta e custosa. A Atlas Comercial sinalizou risco de migração para concorrente caso a capacidade não seja entregue até o fim do prazo comercial (fim do trimestre / fim de novembro, conforme `[09:00]` e `[09:45]`).

A aplicação atual (Node.js, TypeScript, Express, Prisma/MySQL) não possui nenhum mecanismo de eventos, filas ou notificações externas. A mudança de status de pedidos (`OrderService.changeStatus` em `src/modules/orders/order.service.ts`) já executa uma transação sensível envolvendo `orders`, `order_status_history` e atualização de estoque (`stockQuantity`), não podendo sofrer bloqueios de rede nem inconsistências causadas por falhas externas.

---

## Proposta Técnica

A arquitetura proposta mantém a mesma stack e banco MySQL, dividindo a solução em três responsabilidades desacopladas:

1. **Produção atômica de eventos (API):** dentro da mesma transação Prisma de mudança de status, uma função pura verifica quais webhooks ativos do cliente assinam o novo status e grava um **snapshot JSON enxuto** na tabela `webhook_outbox` (UUID, índices em `status` e `created_at`).
2. **Processamento assíncrono (Worker isolado):** um novo processo Node.js (`src/worker.ts`, com `PrismaClient` próprio) consulta a `webhook_outbox` a cada **2 segundos**, assina o corpo com **HMAC-SHA256**, realiza o envio HTTP com timeout de **10 segundos** e aplica retry com backoff exponencial (`1m`, `5m`, `30m`, `2h`, `12h`). Após 5 tentativas de retry sem sucesso, o evento é movido para `webhook_dead_letter`.
3. **Configuração, histórico e operação (API):** endpoints autenticados no módulo `src/modules/webhooks/` permitem CRUD de webhooks (com `customer_id` explícito na requisição, pois o JWT pertence ao usuário operador), rotação de *secret* com janela de 24h, consulta ao histórico de entregas e replay manual da DLQ (restrito à role `ADMIN` e auditado em log).

```mermaid
flowchart LR
    API["API OMS (src/server.ts)\nOrderService.changeStatus"] -->|"Mesma transação SQL\n(snapshot filtrado)"| OUTBOX[("MySQL\nwebhook_outbox")]
    WORKER["Worker separado (src/worker.ts)\nPolling 2s | Single-worker"] -->|"Lê pendentes e atualiza status"| OUTBOX
    WORKER -->|"HTTP POST (TLS, timeout 10s)\nHMAC-SHA256 + X-Event-Id"| CLIENT["Endpoint HTTPS do Cliente B2B"]
    WORKER -->|"Após 5 retries (~15h)"| DLQ[("MySQL\nwebhook_dead_letter")]
    ADMIN["Admin (role ADMIN)"] -->|"POST replay manual\n(auditado em log)"| DLQ
    ADMIN -.->|"Reenfileira pendente"| OUTBOX
```

### Escopo deliberadamente excluído desta proposta
- **Webhooks *inbound*** (clientes enviando eventos para a plataforma) (`[09:02]–[09:03]`).
- **Notificação por e-mail** após falhas consecutivas de entrega (`[09:37]–[09:38]`).
- **Dashboard visual** para clientes gerenciarem webhooks (`[09:39]–[09:40]`).
- **Arquivamento automático** de eventos entregues na outbox (ex.: >30 dias) (`[09:08]`).

---

## Alternativas Consideradas

| Alternativa | Prós | Trade-off / Motivo do descarte | Origem |
|---|---|---|---|
| **Disparo HTTP síncrono em `changeStatus`** | Menos componentes (sem tabela nem worker); entrega imediata no caminho feliz. | Acopla a transação crítica de pedido/estoque à latência e disponibilidade de terceiros. Cliente lento trava outros pedidos e cliente fora do ar gera impasse de rollback. | `[09:03]–[09:06]` |
| **Redis Streams (broker dedicado)** | Infraestrutura nativa de mensageria; retira carga de fila do MySQL. | Exigiria subir e operar nova infraestrutura (ex.: Redis Cluster) para um time pequeno — *overengineering* sem ganho de atomicidade direta com MySQL. | `[09:07]` |
| **Trigger do MySQL para acordar o worker** | Abordagem mais reativa que polling. | MySQL não tem `LISTEN/NOTIFY` nativo (como PostgreSQL); trigger só executa SQL interno e notificações externas exigiriam workarounds frágeis. | `[09:09]` |
| **Retry indefinido com backoff** | Nunca descarta evento automaticamente. | Clientes que desativam ou abandonam endpoints geram eventos presos permanentemente, poluindo a outbox. | `[09:15]` |
| **Apenas 3 tentativas de retry** | Falha rápido e reduz tempo em fila. | Janela (~30 min) insuficiente para manutenções planejadas reais de clientes (já ocorreu janela de 2h). | `[09:16]` |
| **Status `failed` na própria outbox (sem DLQ separada)** | Uma tabela a menos no schema. | Degrada a clareza operacional da fila ativa e dificulta isolamento de evidências para debug e replay manual. | `[09:17]–[09:18]` |
| **Secret global da plataforma** | Configuração única mais simples. | Um único vazamento em log de cliente (cenário já ocorrido) comprometeria todos os clientes simultaneamente. | `[09:21]–[09:22]` |
| **Garantia *exactly-once*** | Dispensa deduplicação no cliente. | Exige coordenação bidirecional complexa e transações distribuídas entre sistemas independentes; *at-least-once* com `X-Event-Id` é padrão de mercado. | `[09:25]` |
| **Renderizar payload apenas no envio (guardar só `order_id`)** | Linhas menores na outbox. | Se o pedido mudar antes da entrega/retry/replay, o evento perde o estado histórico exato do momento da transição. | `[09:51]–[09:52]` |

---

## Questões em Aberto

Os pontos abaixo foram levantados na reunião e permanecem **não decididos ou adiados** para observação ou revisões futuras:

1. **Rate limiting de saída por cliente (`[09:38]–[09:39]`):** se um cliente tiver 50 pedidos mudando de status em 1 minuto, não está definido se limitaremos a taxa de disparos. Decisão atual: *observar em produção e decidir depois*.
2. **Política de arquivamento e retenção da `webhook_outbox` (`[09:08]`):** mencionou-se arquivar linhas entregues após ~30 dias, mas o mecanismo, retenção exata e janela de execução ficaram fora desta fase e precisarão ser definidos conforme o crescimento da tabela.
3. **Estratégia de escala horizontal do worker e ordenação (`[09:12]–[09:13]`):** enquanto houver apenas um worker, a ordenação por `order_id` é implícita. Quando for necessário escalar para múltiplos workers, será preciso decidir entre particionamento por `order_id` ou *lock* pessimista.
4. **Endurecimento de RBAC para configuração de webhooks (`[09:36]–[09:37]`):** na v1, qualquer usuário autenticado pode executar o CRUD de webhooks (apenas replay de DLQ exige `ADMIN`). Permanece em aberto quando e como restringir essas permissões.
5. **Alertas proativos de falha (e-mail) (`[09:37]–[09:38]`):** a sugestão de enviar e-mail ao cliente após 3 falhas consecutivas foi adiada para fase futura, condicionada à medição do impacto real em produção.
6. **Validação de detalhes da assinatura durante o *grace period* de 24h (`[09:21]–[09:22]`, `[09:46]`):** a revisão de segurança de 2 dias úteis da Sofia precisa confirmar os detalhes finais de geração/armazenamento de *secret* e verificação HMAC durante a janela de transição com duas *secrets* válidas.

---

## Impacto e Riscos

- **Impacto no caminho crítico de pedidos:** `OrderService.changeStatus` ganhará uma consulta de assinaturas ativas e uma inserção na `webhook_outbox` dentro da mesma transação. O impacto tende a ser baixo, mas deve ser validado com testes de integração/carga.
- **Carga adicional e crescimento do MySQL:** o polling a cada 2 segundos gera leitura contínua (mitigada por índices em `status` e `created_at` e leitura em lote pequeno), e a tabela crescerá enquanto não houver rotina de expurgo.
- **Novo componente operacional (`src/worker.ts`):** exige deploy, monitoramento, reinício automático e *graceful shutdown* separados da API.
- **Risco de processamento duplicado no cliente:** por adotar *at-least-once*, clientes que não implementarem deduplicação via `X-Event-Id` podem processar o mesmo evento mais de uma vez. Mitigação: destaque explícito no portal de desenvolvedor (`[09:26] Marcos`).
- **Risco de vazamento de *secret*:** mitigado por *secret* isolada por endpoint, rotação com *grace period* de 24h, redação em logs Pino (`src/shared/logger/index.ts`), TLS obrigatório e revisão de segurança de 2 dias úteis antes do deploy.
- **Risco de prazo:** a estimativa de 3 sprints inclui a revisão de segurança da Sofia e depende de alinhamento de expectativa com a Atlas Comercial (`[09:45]–[09:47]`).

---

## Decisões Relacionadas

- [ADR-001: Padrão Outbox no MySQL](adrs/ADR-001-padrao-outbox-no-mysql.md)
- [ADR-002: Worker em Processo Separado com Polling de 2 Segundos](adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e DLQ em Tabela Separada](adrs/ADR-003-politica-de-retry-backoff-e-dlq.md)
- [ADR-004: Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação de 24h](adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md)
- [ADR-005: Entrega At-Least-Once com Deduplicação via X-Event-Id](adrs/ADR-005-entrega-at-least-once-com-event-id.md)
- [ADR-006: Reuso dos Padrões Existentes do Projeto no Módulo de Webhooks](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
- [ADR-007: Snapshot do Payload na Inserção e Filtragem por Status na Outbox](adrs/ADR-007-snapshot-do-payload-e-filtragem-na-insercao.md)
- [ADR-008: Ordenação Implícita por Pedido em Topologia Single-Worker](adrs/ADR-008-ordenacao-implicita-por-pedido-em-single-worker.md)

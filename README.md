# Da Reunião ao Documento: Design Docs — Sistema de Webhooks de Pedidos

## Sobre o desafio

Este desafio foi muito interessante de fazer. A primeira coisa que fiz foi criar um arquivo com toda a descrição do desafio para ser guide da IA durante a confecção dos documentos. Isso se mostrou muito útil e assertivo do início ao fim. Também fiz a leitura completa da `TRANSCRICAO.md` para entender o contexto do negócio.

Depois disso, segui a ordem de execução sugerida no desafio. Em cada etapa tentei abrir novos chats para garantir que a IA tivesse o contexto necessário para realizar cada etapa. No final da geração dos documentos, fiz a leitura deles e algumas rodadas de validação para ajustar o que era necessário.

---

## Ferramentas de IA utilizadas

- **Antigravity (agente de código com leitura do repositório e execução de terminal):** utilizado para inspecionar os módulos reais da aplicação (`src/`, `prisma/`, `tests/`), analisar a transcrição (`TRANSCRICAO.md`), estruturar e gerar os documentos (`ADRs`, `RFC`, `FDD`, `PRD`, `TRACKER` e este `README`), além de executar scripts de validação automatizada sobre links, caminhos de arquivo e timestamps. O modelo usado em todo o processo de confecção dos documentos foi o Gemini Helium High. A primeira seção de revisão geral foi feita com o modelo Gemini Neon High.
- **Codex:** usado para fazer as últimas revisões dos documentos e garantir que tudo estava conforme as regras e critérios de aceite do desafio.

---

## Workflow adotado

A produção seguiu uma abordagem **de dentro para fora** (das decisões fechadas até a consolidação de produto e auditoria transversal), evitando duplicação de conteúdo entre os documentos:

1. **Documento-guia do desafio (`docs/guides/guide.txt`):** primeiro, consolidação do conteúdo completo do desafio (objetivos, fronteiras entre documentos, requisitos e critérios de aceite) em um arquivo de referência dedicado para guiar a IA durante toda a confecção e revisão dos documentos.
2. **Exploração de contexto (código + transcrição):** leitura integral de `TRANSCRICAO.md` e mapeamento dos padrões reais do projeto.
3. **ADRs primeiro (`docs/adrs/ADR-001` a `ADR-008`):** registro isolado das decisões arquiteturais fechadas na reunião, cada uma com contexto, alternativas descartadas, consequências e trade-offs explícitos.
4. **RFC (`docs/RFC.md`):** consolidação da proposta técnica em nível de arquitetura, destacando as alternativas descartadas, questões em aberto e links diretos para os ADRs — sem descer ao detalhe de implementação.
5. **FDD (`docs/FDD.md`):** especificação técnica profunda com fluxos (outbox, worker, retry, DLQ e replay), contratos HTTP/outbound, matriz de erros `WEBHOOK_*`, resiliência, observabilidade e seção obrigatória de integração arquivo a arquivo com o código existente.
6. **PRD (`docs/PRD.md`):** consolidação em nível de produto/negócio (problema, público, objetivos e métricas quantitativas, escopo e fora de escopo, RF-01 a RF-12, RNFs, riscos, critérios de aceite e estratégia de testes).
7. **Tracker (`docs/TRACKER.md`):** varredura de todos os documentos prontos ligando **135 itens** à sua origem exata em `TRANSCRICAO.md` ou no código-fonte, seguida de validação automatizada em Python.
8. **README do processo (`README.md`):** documentação final da jornada e da estrutura do pacote entregue.
9. **Análise manual do README (`README.md`):** revisão manual mais detalhada do texto para garantir a descrição exata do que foi feito em cada etapa do processo.
10. **Revisão manual dos documentos:** leitura e revisão manual de cada documento gerado (`ADRs`, `RFC`, `FDD`, `PRD` e `TRACKER`), com alguns ajustes e adequações realizados pontualmente para melhorar clareza, completude e aderência ao desafio.
11. **Revisão final (2 sessões):** duas sessões dedicadas de revisão geral sobre todo o pacote para garantir conformidade com as regras, os critérios de aceite e as dicas finais do desafio.

---

## Prompts customizados

Abaixo estão alguns prompts utilizados no processo de desenvolvimento do desafio. Foi algo bem simples e se mostrou muito eficaz, muito provavelmente pela qualidade do modelo usado:

### 1. Inicio da jornada

```text
Preciso iniciar esse desafio do mba que estou fazendo. Dê uma olhada primeiro no arquivo guide.txt e me diz o que entendeu sobre o desafio.
```

### 2. Pedindo a revisão do PRD.md já que era o último arquivo de documentação gerado pra ver se estava coerente com todos os documentos gerados anteriormente a ele

```text
Revise o PRD gerado pra termos certeza que está de acordo com guide.txt 
```

### 3. Revisão geral em fluxo ordenado (PRD → FDD → RFC → ADRs)

```text
quero que revise os documentos gerados nesse desafio (ADRs, RFC, FDD, PRD) seguindo o seguinte fluxo:
- Primeiro revise o PRD
- Depois FDD
- Depois RFC
- Depois os ADRs
A revisão deve ser conferida com os objetivos, contexto, requisitos, criterios de aceite e dicas finais descritos no arquivo /docs/guides/guide.txt
```

---

## Iterações e ajustes

O processo exigiu ciclos de geração, inspeção crítica contra o código/transcrição e correção pontual antes de fechar cada entregável — ao todo, foram **4 iterações principais** até chegar ao resultado final. Alguns ajustes concretos foram:

1. **Revisão e ajuste do `docs/PRD.md` contra o guia e o código:** após comparar o PRD com `docs/guides/guide.txt`, `TRANSCRICAO.md` e o código-fonte, foram feitos ajustes pontuais: status alinhado para `"Em revisão"` (como no `RFC.md`); nota de fronteira explicitando o prefixo `/api/v1` e remetendo detalhes de índices/contratos ao `FDD.md`; métrica de latência corrigida para espera de polling de até 2s no pior caso (`[09:10]`); inclusão do estado `active` (ativar/desativar) no escopo, `RF-01` e `RF-03` (`[09:21]`); dependências enxugadas e remoção de índices específicos em riscos; correção da mitigação de logs Pino (indicando que `secret`/`previousSecret` e `X-Signature` ainda precisam ser adicionados ao `redactPaths`); e marcação da não exposição da *secret* em listagem/consulta como derivação de segurança a confirmar na revisão da Sofia (`[09:46]`).
2. **Validação automatizada do `docs/TRACKER.md` com script Python:** logo após a criação do tracker, foi executado um script Python para auditar cada linha contra `TRANSCRICAO.md` e o repositório (contagem de colunas, IDs únicos, existência de todos os arquivos citados em `Documento` e `Localização`, correspondência literal `[hh:mm] Nome` na transcrição e percentuais do resumo). Na primeira execução, o script detectou uma divergência entre o resumo informado (**134 itens**: 82,8% `TRANSCRICAO` / 17,2% `CODIGO`) e a tabela real (**135 linhas**: 82,2% / 17,8%). Além disso, foram incluídos os 5 códigos de erro propostos no FDD que ainda faltavam na matriz (`WEBHOOK_CUSTOMER_NOT_FOUND`, `WEBHOOK_INVALID_STATUS_FILTER`, `WEBHOOK_DEAD_LETTER_NOT_FOUND`, `WEBHOOK_DELIVERY_FAILED` e `WEBHOOK_DELIVERY_TIMEOUT`). O script foi reexecutado e validou o fechamento final com **135 itens** (**111 `TRANSCRICAO` — 82,2%** e **24 `CODIGO` — 17,8%**), sem erros de caminho, ID ou timestamp.
3. **Revisão geral em fluxo ordenado (`PRD → FDD → RFC → ADRs`) e alinhamento do `TRACKER.md`:** na rodada final de revisão contra `docs/guides/guide.txt`, `TRANSCRICAO.md` e o código-base, foram identificados e corrigidos pontos sutis de consistência técnica e entre documentos:
   - **`docs/FDD.md`:** correção da herança dos erros `404` (`WEBHOOK_NOT_FOUND`, `WEBHOOK_CUSTOMER_NOT_FOUND`, `WEBHOOK_DEAD_LETTER_NOT_FOUND`) para estender diretamente `AppError` (já que `NotFoundError` em `src/shared/errors/http-errors.ts` fixa o código `'NOT_FOUND'`); eliminação de ambiguidade no replay da DLQ, definindo explicitamente a reativação da linha original em `webhook_outbox` para preservar `eventId` sem conflito de chave primária (`P2002`); e inclusão de nota de *crash recovery* para registros presos em `PROCESSING` em caso de queda abrupta do worker.
   - **`docs/PRD.md` e `docs/RFC.md`:** harmonização da terminologia de retry para *"5 tentativas de retry após a falha inicial"* (alinhando com a tabela de backoff do FDD e o ADR-003) e remoção de detalhes de implementação (`previousSecret` / `redactPaths`) da seção de riscos do PRD para manter a fronteira de produto/negócio.
   - **`docs/adrs/ADR-003` e `ADR-007`:** padronização das rotas com o prefixo `/api/v1` (`POST /api/v1/admin/webhooks/dead-letter/:id/replay` e `GET /api/v1/orders/:id`), preservando a referência à forma abreviada da transcrição.
   - **`docs/TRACKER.md`:** revalidação completa das 135 linhas (0 erros) e sincronização de redação nos itens `FDD-ERR-06`, `FDD-FLX-03`, `FDD-RES-02`, `ADR-003` e `ADR-007-PAY` com os ajustes acima.
4. **Enriquecimento dos contratos públicos na seção 5 do `docs/FDD.md`:** revisão manual identificou que os contratos da seção 5 (*Contratos públicos*, itens `5.1` a `5.8`) estavam superficiais por listarem apenas os status codes sem exemplos concretos de retorno de erro (além de um rótulo incorreto de status HTTP no `Request` do item `5.1`). Foram corrigidos o cabeçalho de `Request` no `5.1` e incluídos exemplos reais de resposta no padrão do `errorMiddleware` (`400 Bad Request` no `5.1`, `401 Unauthorized` no `5.2`, `404 Not Found` no `5.3`, `204 No Content` e `404 Not Found` no `5.4`, `404 Not Found` no `5.6`, `403 Forbidden` no `5.7` e `503 Service Unavailable` no contrato outbound `5.8`).

---

## Como navegar a entrega

Ordem sugerida de leitura:

1. **[docs/PRD.md](docs/PRD.md)** — visão de produto, problema dos clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo), escopo, fora de escopo, requisitos funcionais/não funcionais, riscos e critérios de aceite.
2. **[docs/RFC.md](docs/RFC.md)** — proposta técnica em nível de arquitetura, alternativas descartadas e questões em aberto para revisão do time.
3. **ADRs em `docs/adrs/`** — decisões arquiteturais isoladas:
   - [ADR-001: Padrão Outbox no MySQL](docs/adrs/ADR-001-padrao-outbox-no-mysql.md)
   - [ADR-002: Worker em Processo Separado com Polling de 2 Segundos](docs/adrs/ADR-002-worker-separado-em-polling.md)
   - [ADR-003: Política de Retry com Backoff Exponencial e DLQ](docs/adrs/ADR-003-politica-de-retry-backoff-e-dlq.md)
   - [ADR-004: Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação de 24h](docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md)
   - [ADR-005: Entrega At-Least-Once com Deduplicação via X-Event-Id](docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md)
   - [ADR-006: Reuso dos Padrões Existentes do Projeto](docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
   - [ADR-007: Snapshot do Payload na Inserção e Filtragem por Status](docs/adrs/ADR-007-snapshot-do-payload-e-filtragem-na-insercao.md)
   - [ADR-008: Ordenação Implícita por Pedido em Single-Worker](docs/adrs/ADR-008-ordenacao-implicita-por-pedido-em-single-worker.md)
4. **[docs/FDD.md](docs/FDD.md)** — especificação de implementação: fluxos, contratos HTTP/outbound, matriz de erros `WEBHOOK_*`, resiliência, observabilidade e integração arquivo a arquivo com o sistema existente.
5. **[docs/TRACKER.md](docs/TRACKER.md)** — matriz transversal de rastreabilidade (135 itens) ligando cada artefato a [TRANSCRICAO.md](TRANSCRICAO.md) ou aos arquivos reais do código-fonte.

---

### Referência do enunciado original

Repositório base do desafio: https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia

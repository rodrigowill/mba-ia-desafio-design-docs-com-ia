# ADR-002: Worker em Processo Separado com Polling de 2 Segundos

## Status

Aceito

- **Data:** Reunião técnica de quinta-feira (ver `TRANSCRICAO.md`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM)
- **Origem:** `TRANSCRICAO.md` (`[09:01]`–`[09:02]`, `[09:09]`–`[09:11]`, `[09:28]`–`[09:30]`) e código existente (`src/server.ts`, `src/config/database.ts`, `package.json`)

## Contexto

Com os eventos gravados na tabela `webhook_outbox` no MySQL ([ADR-001](ADR-001-padrao-outbox-no-mysql.md)), é necessário um mecanismo para lê-los e efetuar os disparos HTTP para os clientes B2B. O requisito de latência validado pelo PM junto aos clientes é que qualquer entrega abaixo de **10 segundos** atende à expectativa de "tempo real" (`[09:02] Marcos`).

Além disso, o processo principal da API HTTP (`src/server.ts`) pode ser reiniciado ou escalado de forma independente, e o MySQL não possui um mecanismo nativo de pub/sub push como o `LISTEN/NOTIFY` do PostgreSQL.

## Decisão

1. Executar o processamento de webhooks em um **processo Node.js separado** da API HTTP (`[09:11] Diego`).
2. Criar um novo entry-point **`src/worker.ts`** (seguindo o padrão de `src/server.ts`) e um script **`npm run worker`** no `package.json` (`[09:11] Larissa`). A lógica de processamento residirá dentro do módulo `src/modules/webhooks/` (ex.: `webhook.worker.ts` ou `webhook.processor.ts`) (`[09:28] Bruno`).
3. O worker utilizará uma **instância própria de `PrismaClient`** (via `createPrismaClient()` em `src/config/database.ts`), conectada ao mesmo banco e mesma `DATABASE_URL` (`[09:29] Diego`, `[09:30] Bruno`).
4. O consumo será feito via **polling em loop a cada 2 segundos**, buscando em lote pequeno os eventos pendentes mais antigos (`created_at`) (`[09:08] Diego`, `[09:09] Diego`, `[09:10] Larissa`).

## Alternativas Consideradas

### 1. Executar o worker dentro do mesmo processo da API (`src/server.ts`)
- **Prós:** Menos um processo para deploy e monitoramento; compartilha o mesmo pool de conexões Prisma.
- **Contras:** Reinicializações ou crashes da API interrompem imediatamente o processamento da outbox; tráfego HTTP e processamento de fila disputam event loop e memória no mesmo processo.
- **Motivo do descarte:** Rejeitado para isolar ciclo de vida e resiliência da API e do worker (`[09:11] Diego`).

### 2. Trigger no banco MySQL para notificar o worker
- **Prós:** Abordagem potencialmente mais reativa que polling.
- **Contras:** O MySQL não oferece listener nativo tipo `LISTEN/NOTIFY` do PostgreSQL. Triggers no MySQL executam apenas SQL interno; notificar um processo externo exigiria workarounds frágeis (como escrever em arquivo ou disparar endpoint HTTP a partir do banco).
- **Motivo do descarte:** Complexidade desnecessária e acoplamento frágil no banco (`[09:09] Diego`).

## Consequências

### Positivas
- **Atende ao SLA com folga:** polling de 2 segundos mantém a latência muito abaixo do limite de 10 segundos aceito pelos clientes (`[09:02] Marcos`, `[09:10] Larissa`).
- **Isolamento operacional:** reinícios ou deploy da API não param o worker, e falhas no worker não derrubam o atendimento REST.
- **Simplicidade de stack:** mesma base de código, mesmo banco MySQL e mesmo padrão de inicialização/shutdown gracioso de `src/server.ts`.

### Negativas
- **Latência mínima no pior caso:** um evento pode aguardar até ~2 segundos antes de iniciar o envio (`[09:10] Larissa`).
- **Queries periódicas mesmo ocioso:** o worker consulta o banco a cada 2 segundos mesmo quando não há eventos pendentes.
- **Mais um processo para operar:** exige gerenciar, monitorar e configurar *graceful shutdown* (`SIGINT`/`SIGTERM`) para `src/worker.ts` em produção, além de manter pool de conexão separado no MySQL.

### Trade-off explícito
Aceitamos o overhead contínuo de uma consulta leve a cada 2 segundos e a latência de até 2s para o início da entrega em troca de **simplicidade de implementação** no MySQL e **isolamento de falhas** entre API e worker.

## Referências

- `TRANSCRICAO.md`: `[09:01]–[09:02]`, `[09:09]–[09:11]`, `[09:28]–[09:30]`
- `src/server.ts`: referência de bootstrap e *graceful shutdown*
- `src/config/database.ts`: factory `createPrismaClient()`
- `package.json`: scripts de execução da aplicação (`dev`, `start`)
- [ADR-001: Padrão Outbox no MySQL](ADR-001-padrao-outbox-no-mysql.md)
- [ADR-008: Ordenação Implícita por Pedido em Single-Worker](ADR-008-ordenacao-implicita-por-pedido-em-single-worker.md)

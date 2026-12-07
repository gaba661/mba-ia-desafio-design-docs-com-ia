# FDD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| Versão | 1.0 (rascunho para a sessão de revisão com Bruno e Diego, `[09:50] Larissa`) |
| Data | 2026-12-07 |
| Responsável | Gabriel Carlota |
| Base | 7 ADRs aceitos ([índice](adrs/README.md)), [RFC](RFC.md) (questões em aberto por ID `RFC-QA-NN`), [TRANSCRICAO.md](../TRANSCRICAO.md) e o código do repositório |

Convenções deste documento:
- O porquê de cada decisão está no ADR indicado no início de cada bloco; aqui só o como.
- Tudo que a reunião não decidiu leva o rótulo **Proposta deste FDD (não decidido na reunião)** e a fala que cria a necessidade, ou aponta a questão `RFC-QA-NN` do [RFC](RFC.md#questões-em-aberto).
- Arquivos que ainda não existem aparecem só pelo nome, nunca com caminho completo (tabela "Arquivos a criar", na seção de integração).
- Três convenções de nome convivem, cada uma no seu lugar: API de configuração em camelCase (como `src/modules/orders/order.schemas.ts`), colunas Prisma em camelCase com tabela snake_case via `@@map` (como `prisma/schema.prisma`) e payload enviado ao cliente em snake_case, como ditado em `[09:43] Diego`.

## Contexto e motivação técnica

Decisão: [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md), [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)

- Três clientes B2B consultam o `GET /orders` de tempos em tempos para saber se o status mudou; querem ser avisados em menos de 10 segundos (`[09:00] Marcos`, `[09:02] Marcos`). Só saída, da plataforma para o cliente (`[09:02] Marcos`).
- Hoje a aplicação não tem nenhum mecanismo de evento, fila ou notificação externa. A mudança de status acontece em `changeStatus` de `src/modules/orders/order.service.ts`, dentro de um `this.prisma.$transaction` que valida a transição (`canTransition` de `src/modules/orders/order.status.ts`), debita estoque em PENDING → PAID ou repõe em cancelamento de PAID/PROCESSING, atualiza o pedido e grava `orderStatusHistory`.
- O que muda tecnicamente:
  - essa transação passa a gravar o evento numa outbox (`webhook_outbox`) quando algum webhook do customer quer aquele status (`[09:40] Bruno`, `[09:34] Bruno`);
  - um processo novo, o worker, lê a outbox a cada 2 s, assina e envia o HTTP, retenta e manda para a DLQ (`webhook_dead_letter`) o que esgotar as tentativas (`[09:09] Diego`, `[09:18] Diego`);
  - um módulo novo `webhooks`, no padrão dos módulos existentes, expõe o CRUD de configuração, o histórico de entregas e o replay da DLQ (`[09:27] Bruno`).
- Restrições que moldam a implementação: mesmo MySQL, mesmo Prisma, nenhuma infraestrutura nova (`[09:07] Diego`, `[09:11] Diego`); reuso de `AppError`, Pino, middleware de erro, Zod (`[09:30] Larissa`) e `requireRole` (`[09:36] Larissa`); prazo de 3 sprints com revisão de segurança incluída (`[09:46] Larissa`, `[09:47] Larissa`).

## Objetivos técnicos

| ID | Objetivo | Meta verificável | Origem |
|---|---|---|---|
| FDD-OBJ-01 | Atomicidade entre mudança de status e evento | Status mudou se, e só se, há linha na outbox para cada webhook interessado; falha na outbox desfaz a mudança | `[09:40] Bruno`, `[09:41] Diego` |
| FDD-OBJ-02 | Latência de notificação | Do commit da mudança ao primeiro envio HTTP: abaixo de 10 segundos; o polling acrescenta até ~2 s | `[09:02] Marcos`, `[09:09] Diego` |
| FDD-OBJ-03 | Entrega resiliente | Timeout de 10 s; envio inicial + 5 retentativas em 1 min / 5 min / 30 min / 2 h / 12 h; depois DLQ | `[09:42] Diego`, `[09:17] Larissa`, [RFC-QA-06](RFC.md#questões-em-aberto) |
| FDD-OBJ-04 | Autenticidade e integridade | Todo envio leva `X-Signature` com HMAC-SHA256 do corpo, com secret única por endpoint | `[09:22] Sofia` |
| FDD-OBJ-05 | Deduplicação possível no cliente | `X-Event-Id` estável entre retentativas e replay do mesmo evento | `[09:25] Diego`, [RFC-QA-09](RFC.md#questões-em-aberto) |
| FDD-OBJ-06 | Ordem por pedido | Com um único worker, eventos de um pedido saem na ordem de criação na outbox | `[09:12] Diego`, `[09:13] Larissa` |
| FDD-OBJ-07 | Payload enxuto e limitado | Os campos de `[09:43] Diego`, sem items; a lista falada é aberta ("tipo total_cents") e fechá-la em `total_cents` é Proposta deste FDD (não decidido na reunião); corpo acima de 64 KB não é enviado | `[09:43] Diego`, `[09:24] Larissa` |
| FDD-OBJ-08 | Reuso do código existente | Nenhuma dependência nova no `package.json` (Proposta deste FDD (não decidido na reunião), derivada de "reuso máximo"); erros `WEBHOOK_*` saem pelo middleware atual sem alterá-lo | `[09:30] Larissa` (reuso máximo), `[09:29] Bruno` (middleware) |

## Escopo e exclusões

Incluído:
- Tabelas `webhook_outbox` e `webhook_dead_letter` (nomes ditos em `[09:06] Diego` e `[09:18] Diego`), mais as tabelas de configuração e de histórico de entregas (nomes propostos, ver modelo de dados).
- Função `publishWebhookEvent(tx, order, fromStatus, toStatus)` chamada por `changeStatus` (`[09:41] Bruno`).
- Worker em processo separado, com entry-point próprio e script `npm run worker` (`[09:11] Larissa`).
- Filtro por status na inserção e snapshot do payload ([ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)).
- Assinatura HMAC-SHA256, secret por endpoint, rotação com 24 h de convivência (`[09:21] Sofia`).
- Endpoints FDD-CONTRATO-01 a 07 e o contrato de saída FDD-CONTRATO-08.
- Logs de auditoria do replay (`[09:36] Sofia`) e consultas de métricas sobre as tabelas.

Excluído (com origem):

- Exclusões de produto: ver [PRD, Fora de escopo](PRD.md#fora-de-escopo) (PRD-ESC-01 a PRD-ESC-08).
- Exclusões técnicas deste FDD:

| ID | Item | Situação | Origem |
|---|---|---|---|
| FDD-ESC-09 | Itens do pedido no payload | Fora: cliente consulta `GET /orders/:id` | `[09:43] Diego` |
| FDD-ESC-10 | Evento na criação do pedido (status inicial PENDING, gravado em `create`, sem `changeStatus`) | Não gera evento até decisão | `[09:40] Bruno`, [RFC-QA-11](RFC.md#questões-em-aberto) |
| FDD-ESC-11 | Evento na exclusão de pedido (`delete` em `src/modules/orders/order.service.ts`) | Não discutido; não gera evento | `[09:40] Bruno` (escopo = `changeStatus`) |
| FDD-ESC-12 | Permissão restrita por dono do customer no CRUD | "Mais pra frente" | `[09:37] Sofia`, [RFC-QA-04](RFC.md#questões-em-aberto) |
| FDD-ESC-13 | Endpoint de listagem da DLQ | Proposta deste FDD (não decidido na reunião): fora desta entrega; até a decisão, o ADMIN consulta a tabela para achar o id do replay | `[09:18] Diego` (só o replay foi pedido), [RFC-QA-13](RFC.md#questões-em-aberto) |

## Fluxos detalhados

Decisão: [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md), [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md), [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)

Diagrama de sequência do caminho completo (mudança de status → outbox → worker → cliente → retry ou DLQ):

```mermaid
sequenceDiagram
    autonumber
    participant API as API (OrderService.changeStatus)
    participant DB as MySQL
    participant W as Worker (processo separado)
    participant C as Endpoint do cliente
    API->>DB: BEGIN; update order; insert order_status_history
    API->>DB: publishWebhookEvent(tx): lê webhooks ativos do customer
    alt algum webhook quer to_status
        API->>DB: insert webhook_outbox (1 linha por webhook, PENDING, payload renderizado)
    end
    API->>DB: COMMIT (ou ROLLBACK de tudo)
    loop a cada 2 s
        W->>DB: busca PENDING/FAILED vencidos, mais antigos primeiro, lote pequeno
        W->>DB: marca PROCESSING
        W->>C: POST url (X-Event-Id, X-Webhook-Id, X-Timestamp, X-Signature)
        alt 2xx em até 10 s
            W->>DB: DELIVERED + linha em histórico de entregas
        else falha e restam retentativas
            W->>DB: FAILED + próxima tentativa (1m/5m/30m/2h/12h)
        else retentativas esgotadas ou erro não retentável
            W->>DB: insert webhook_dead_letter; remove da outbox
        end
    end
```

Estados da linha na `webhook_outbox` (estados ditos em `[09:08] Diego`: pendente, processando, falhou, entregue). Proposta deste FDD (não decidido na reunião): "falhou" (`FAILED`) é estado intermediário, "aguardando nova tentativa"; a falha permanente sai da outbox para a `webhook_dead_letter` (`[09:18] Diego`), o que resolve a convivência dos dois conceitos.

```mermaid
stateDiagram-v2
    [*] --> PENDING: publishWebhookEvent (na transação) ou replay
    PENDING --> PROCESSING: worker reivindica
    PROCESSING --> DELIVERED: resposta 2xx
    PROCESSING --> FAILED: timeout, não 2xx ou erro de conexão, com retentativa restante
    FAILED --> PROCESSING: nextAttemptAt vencido
    PROCESSING --> PENDING: worker reiniciou com a linha em PROCESSING
    PROCESSING --> DeadLetter: retentativas esgotadas ou erro não retentável
    DeadLetter --> [*]: linha removida da outbox e gravada em webhook_dead_letter
    DELIVERED --> [*]
```

### Criação do evento na outbox

Decisão: [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md), [ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)

**FDD-FLUXO-01** Criação do evento na outbox (na transação de `changeStatus`):

1. `changeStatus` segue igual até `tx.orderStatusHistory.create(...)`.
2. Logo depois, e antes do `tx.order.findUnique` que monta o retorno, chama `publishWebhookEvent(tx, order, from, to)` com o mesmo `tx` (`[09:41] Bruno`). `order` é o registro lido no início da transação (tem `id`, `orderNumber`, `customerId`, `totalCents`).
3. A função lê os webhooks ativos do customer: `tx.webhook.findMany({ where: { customerId: order.customerId, active: true } })`.
4. Filtra em memória os que têm `toStatus` na lista `statuses` (`[09:33] Marcos`). Se nenhum quer, retorna sem inserir nada (`[09:34] Bruno`).
5. Gera um `eventId` (UUID v4, com a lib `uuid` que o projeto já usa em `src/middlewares/request-logger.middleware.ts`) e renderiza o payload uma vez, como string JSON (snapshot, `[09:52] Larissa`), com os campos de FDD-CONTRATO-08.
6. Insere com `tx.webhookOutbox.createMany` uma linha por webhook interessado, todas com o mesmo `eventId` e o mesmo `payload`, `status = PENDING`, `attempts = 0`, `nextAttemptAt = now`.
7. Qualquer erro em 3 a 6 propaga: a transação dá rollback e a mudança de status não acontece (`[09:40] Bruno`). O cliente da API recebe o 500 atual do middleware de erro.

Escolhas deste fluxo:
- Proposta deste FDD (não decidido na reunião): **uma linha por webhook interessado**, com `eventId` compartilhado entre as linhas da mesma mudança. Necessidade: `[09:25] Diego` ("único por evento") e `[09:44] Sofia` (cliente com vários cadastros). Consequência: cada endpoint tem retry e DLQ independentes; o `X-Event-Id` identifica o evento e o `X-Webhook-Id` identifica o destino. Decisão final em [RFC-QA-08](RFC.md#questões-em-aberto).
- Proposta deste FDD (não decidido na reunião): o limite de 64 KB **não** é checado aqui, e sim no worker. Checar dentro da transação faria um payload grande derrubar a mudança de status (`[09:40] Bruno`). Os campos de `[09:43] Diego` cabem com folga ("Nenhum evento nosso vai chegar perto disso", `[09:24] Diego`).
- Proposta deste FDD (não decidido na reunião): nenhum log dentro da função, porque ela roda antes do commit e o log sairia mesmo em rollback.
- `PENDING` nunca é destino de transição em `src/modules/orders/order.status.ts`; por isso o schema do cadastro recusa `PENDING` na lista `statuses` (ver FDD-CONTRATO-01).

Esboço da integração (Proposta deste FDD (não decidido na reunião) quanto aos nomes internos; assinatura literal de `[09:41] Bruno`):

```ts
// no módulo de webhooks (arquivo novo webhook.publisher.ts)
export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: Pick<Order, 'id' | 'orderNumber' | 'customerId' | 'totalCents'>,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void>;

// em OrderService.changeStatus, logo após tx.orderStatusHistory.create(...)
await publishWebhookEvent(tx, order, from, to);
```

### Processamento pelo worker

Decisão: [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md), [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)

**FDD-FLUXO-02** Processamento pelo worker:

1. **Inicialização** (novo entry-point `worker.ts`, ao lado de `src/server.ts` e no mesmo molde): usa o singleton `prisma` exportado por `src/config/database.ts`; como o worker é outro processo Node, esse singleton já é uma instância própria dele, como pede `[09:30] Bruno` ("PrismaClient é por processo"), sem chamar `createPrismaClient()` de novo. Registra SIGINT/SIGTERM e loga `worker_started`.
2. **Recuperação de órfãs**: como só existe um worker (`[09:12] Diego`), toda linha em `PROCESSING` na partida é sobra de uma execução interrompida e volta para `PENDING` (log `webhook_orphans_recovered`). Proposta deste FDD (não decidido na reunião); a lacuna está no [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md). Pode gerar reenvio, coberto pelo at-least-once (`[09:24] Diego`).
3. **Ciclo a cada 2 s** (`[09:09] Diego`, decidido em `[09:10] Larissa`): busca até `BATCH_SIZE` linhas com `status IN (PENDING, FAILED)` e `nextAttemptAt <= now`, ordenadas por `createdAt` ascendente ("pendentes mais antigos", `[09:09] Diego`; "batch pequeno", `[09:08] Diego`).
4. Marca o lote como `PROCESSING` (`lockedAt = now`) num `updateMany` filtrado pelos ids e pelo status lido.
5. Processa as linhas **uma a uma, em sequência**, para manter a ordem de criação (`[09:12] Diego`). Para cada linha:
   1. Carrega o webhook. Inexistente ou `active = false` → DLQ com `WEBHOOK_INACTIVE`, sem HTTP (Proposta deste FDD (não decidido na reunião); lacuna do [ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)).
   2. Registro sem secret → DLQ com `WEBHOOK_SECRET_REQUIRED`, sem HTTP. Código citado em `[09:28] Bruno`; como a secret é gerada pela plataforma (`[09:31] Marcos`), o caso não ocorre no fluxo normal. Proposta deste FDD (não decidido na reunião): invariante defensiva no worker.
   3. `Buffer.byteLength(payload) > 65536` → DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`, sem HTTP e sem retry: erra, não trunca (`[09:23] Sofia`, `[09:24] Larissa`). Proposta deste FDD (não decidido na reunião): 64 KB = 65.536 bytes do corpo serializado.
   4. Calcula `X-Signature` sobre os bytes exatos do corpo (ver FDD-CONTRATO-08) e `X-Timestamp = now` em ISO 8601.
   5. Envia `POST url` com `fetch` nativo do Node 20 e `AbortSignal.timeout(10000)` (`[09:42] Diego`), `redirect: 'manual'`.
   6. Resultado: 2xx → sucesso. Timeout, erro de rede/TLS ou qualquer status fora de 2xx (inclusive 3xx) → falha retentável. Proposta deste FDD (não decidido na reunião) para "o que conta como sucesso".
   7. Numa transação curta: grava uma linha no histórico de entregas (tentativa, sucesso, status HTTP, corpo enviado, corpo da resposta truncado, `startedAt` = momento em que o envio começou, capturado antes do `fetch`, `durationMs`, código de erro) e atualiza a outbox (`DELIVERED`, ou o fluxo de Retry, ou o fluxo de DLQ).
6. **Encerramento** (SIGINT/SIGTERM), Proposta deste FDD (não decidido na reunião): não pega lote novo, termina o envio em curso (no máximo 10 s, o timeout do HTTP), chama `prisma.$disconnect()` e sai, como `src/server.ts`.
7. Erro inesperado no ciclo (ex.: banco fora): loga `webhook_poll_failed` e tenta de novo no próximo ciclo; o processo não cai.

Constantes do worker (no código do módulo, não em variáveis de ambiente):

| Constante | Valor | Origem |
|---|---|---|
| `POLL_INTERVAL_MS` | `2000` | Decidido em `[09:10] Larissa` (`[09:09] Diego`) |
| `BATCH_SIZE` | `10`: Proposta deste FDD (não decidido na reunião), hipótese; a reunião só diz "batch pequeno" | `[09:08] Diego` |
| `REQUEST_TIMEOUT_MS` | `10000` | `[09:42] Diego` |
| `BACKOFF` | 1 min / 5 min / 30 min / 2 h / 12 h | `[09:17] Larissa` |
| `MAX_PAYLOAD_BYTES` | `65536` | `[09:24] Larissa` |

Nada entra em `src/config/env.ts`: os valores decididos na reunião não variam por ambiente, e o tamanho do lote, se precisar de ajuste, muda no código.

### Retry

Decisão: [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)

**FDD-FLUXO-03** Retry:

1. Falha retentável: `attempts += 1`, `lastError = <código>`.
2. Se `attempts <= 5`: `status = FAILED`, `nextAttemptAt = now + BACKOFF[attempts - 1]`, com `BACKOFF = [1 min, 5 min, 30 min, 2 h, 12 h]` (`[09:17] Diego`, `[09:17] Larissa`).
3. Se `attempts = 6` (envio inicial + 5 retentativas falharam): vai para o fluxo de DLQ com `WEBHOOK_RETRIES_EXHAUSTED`.
4. Linha do tempo de um evento que sempre falha: envio inicial em t0; retentativas em t0+1 min, +6 min, +36 min, +2 h 36 min, +14 h 36 min ("quase 15 horas", `[09:17] Diego`).

Leitura adotada para "5 tentativas": envio inicial + 5 retentativas, a única que fecha com 5 intervalos e ~15 h (`[09:16] Diego`, `[09:17] Diego`). Confirmação formal pendente em [RFC-QA-06](RFC.md#questões-em-aberto). Se a decisão for "5 contando o envio inicial", basta tirar o último intervalo da constante (fica 4 retentativas, janela de 2 h 36 min).

Proposta deste FDD (não decidido na reunião), ligada a [RFC-QA-10](RFC.md#questões-em-aberto): uma linha em `FAILED` **não** segura os eventos seguintes do mesmo pedido para o mesmo webhook. Consequência: durante um retry, um evento posterior pode chegar antes; o cliente detecta pela dupla `from_status`/`to_status` e pelo `timestamp` do payload. Segurar a fila por pedido exigiria consulta por `(orderId, webhookId)` a cada ciclo e poderia travar um pedido por até ~15 h.

### DLQ e replay

Decisão: [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)

**FDD-FLUXO-04** Ida para a DLQ (no worker, numa transação):
1. Insere em `webhook_dead_letter` o payload, o motivo (código `WEBHOOK_*`), o detalhe da última falha, o número de tentativas e o timestamp (`[09:18] Diego`).
2. Remove a linha da `webhook_outbox`, para manter a leitura da outbox limpa (`[09:18] Diego`). Proposta deste FDD (não decidido na reunião) para o destino da linha (contradição entre o estado "falhou" de `[09:08] Diego` e a tabela separada).
3. Loga `webhook_moved_to_dead_letter`.

**FDD-FLUXO-05** Replay (FDD-CONTRATO-07, numa transação):
1. `authenticate` + `requireRole('ADMIN')` (`[09:36] Sofia`, `[09:36] Larissa`).
2. Busca a linha da DLQ; inexistente → `WEBHOOK_DEAD_LETTER_NOT_FOUND`; já reprocessada (`replayedAt` preenchido) → `WEBHOOK_ALREADY_REPLAYED`.
3. Webhook inexistente ou inativo → `WEBHOOK_INACTIVE`.
4. Cria uma linha nova na outbox como `PENDING` (`[09:18] Diego`: "Recoloca na outbox como pendente"), com o **mesmo `eventId`** e o **mesmo payload** (snapshot), `attempts = 0`, `nextAttemptAt = now`. Proposta deste FDD (não decidido na reunião), ligada a [RFC-QA-09](RFC.md#questões-em-aberto): preservar o `eventId` permite ao cliente deduplicar um replay de evento que ele talvez já tenha processado.
5. Marca a linha da DLQ com `replayedAt` e `replayedById = req.user.id` e loga `webhook_dead_letter_replayed` com o usuário, para auditoria (`[09:36] Sofia`).
6. Se o reenvio falhar de novo e esgotar as tentativas, nasce uma linha nova na DLQ; a antiga fica como histórico.

## Contratos públicos

Decisão: [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md), [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md), [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)

Regras gerais:
- Prefixo real `/api/v1`, de `src/app.ts`. As rotas literais da reunião foram ditas sem prefixo.
- Autenticação: `Authorization: Bearer <jwt>` via `authenticate` de `src/middlewares/auth.middleware.ts`. CRUD, rotação e deliveries: qualquer role autenticada, "por enquanto" (`[09:37] Sofia`, [RFC-QA-04](RFC.md#questões-em-aberto)). Replay: só `ADMIN`.
- Corpo de erro, de `src/middlewares/error.middleware.ts`: `{ "error": { "code": "...", "message": "...", "details": ... } }` (`details` só quando existe).
- A secret só aparece nas respostas de FDD-CONTRATO-01 e FDD-CONTRATO-05 (`[09:31] Marcos`); nunca em `GET`, `PATCH` ou logs.
- `customer_id` não vem do JWT (`[09:32] Larissa`). Proposta deste FDD (não decidido na reunião), ligada a [RFC-QA-05](RFC.md#questões-em-aberto): **no path**, em `/api/v1/customers/:customerId/webhooks` para cadastro e listagem; as demais rotas usam o id do webhook, como a rota literal `/webhooks/:id/deliveries` (`[09:34] Marcos`). Motivo: "listar os webhooks de um customer" (`[09:33] Bruno`) vira recurso aninhado sem corpo em `GET`.

| ID | Método e caminho | Auth | Origem | Literal ou proposta |
|---|---|---|---|---|
| FDD-CONTRATO-01 | `POST /api/v1/customers/:customerId/webhooks` | autenticado | `[09:31] Marcos` | Proposta deste FDD (não decidido na reunião) para o caminho; verbo literal |
| FDD-CONTRATO-02 | `GET /api/v1/customers/:customerId/webhooks` | autenticado | `[09:33] Bruno` | Proposta deste FDD (não decidido na reunião) para o caminho; verbo literal |
| FDD-CONTRATO-03 | `PATCH /api/v1/webhooks/:id` | autenticado | `[09:33] Bruno` | Proposta deste FDD (não decidido na reunião) para o caminho; verbo literal |
| FDD-CONTRATO-04 | `DELETE /api/v1/webhooks/:id` | autenticado | `[09:33] Bruno` | Proposta deste FDD (não decidido na reunião) para o caminho; verbo literal |
| FDD-CONTRATO-05 | `POST /api/v1/webhooks/:id/rotate-secret` | autenticado | `[09:21] Sofia` | Proposta deste FDD (não decidido na reunião) |
| FDD-CONTRATO-06 | `GET /api/v1/webhooks/:id/deliveries` | autenticado | `[09:34] Marcos` | Literal (com prefixo) |
| FDD-CONTRATO-07 | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` | `ADMIN` | `[09:18] Diego`, `[09:35] Diego` | Literal (com prefixo) |
| FDD-CONTRATO-08 | `POST <url cadastrada>` (saída para o cliente) | HMAC | `[09:43] Diego`, `[09:44] Diego`, `[09:44] Sofia` | Literal (headers e campos) |

### FDD-CONTRATO-01: cadastrar webhook

- Origem: `[09:31] Marcos` ("Endpoint POST. Campos: url, secret é gerada pela gente e devolvida na criação. Lista de status"). Caminho: Proposta deste FDD (não decidido na reunião), [RFC-QA-05](RFC.md#questões-em-aberto).
- Headers: `Authorization: Bearer <jwt>`, `Content-Type: application/json`.
- Validação (Zod, padrão de `src/modules/orders/order.schemas.ts`): `customerId` UUID no path; `url` string URL; `statuses` array não vazio de `OrderStatus` sem `PENDING`. Proposta deste FDD (não decidido na reunião): `url` até 2048 caracteres (tamanho da coluna) e `statuses` sem repetição. O corpo não aceita `secret` (é gerada pela plataforma). A regra https fica no schema Zod do módulo e o service a aplica com `safeParse` (ver Matriz de erros).
- Semântica: cria a configuração ativa, gera a secret (Proposta deste FDD (não decidido na reunião): 32 bytes aleatórios de `node:crypto`, em hex, 64 caracteres; item da revisão de segurança, `[09:46] Sofia`) e devolve a secret uma única vez.

Request:
```http
POST /api/v1/customers/7b1e9c2a-4f0d-4c1e-9a37-2d6f1b8e5a10/webhooks
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{
  "url": "https://hooks.cliente.example/pedidos",
  "statuses": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created`:
```json
{
  "id": "c3a8f5d2-91b4-4e6a-8f0c-5d2e7a1b9c44",
  "customerId": "7b1e9c2a-4f0d-4c1e-9a37-2d6f1b8e5a10",
  "url": "https://hooks.cliente.example/pedidos",
  "statuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "9f2c4e7a1b3d5f60718293a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4",
  "createdAt": "2026-12-07T13:05:12.345Z",
  "updatedAt": "2026-12-07T13:05:12.345Z"
}
```

Response `400` (URL com http):
```json
{
  "error": {
    "code": "WEBHOOK_INVALID_URL",
    "message": "Webhook URL must use https",
    "details": { "url": "http://hooks.cliente.example/pedidos" }
  }
}
```

| Status | Quando |
|---|---|
| 201 | Criado; corpo com `secret` |
| 400 `VALIDATION_ERROR` | Corpo ou path fora do schema (URL malformada, `statuses` vazio ou com `PENDING`) |
| 400 `WEBHOOK_INVALID_URL` | URL bem formada, mas sem `https` (`[09:23] Sofia`) |
| 401 `UNAUTHORIZED` | Sem token ou token inválido |
| 404 `NOT_FOUND` | Customer inexistente (mesmo `NotFoundError('Customer')` que `create` de pedidos usa) |

### FDD-CONTRATO-02: listar webhooks de um customer

- Origem: `[09:33] Bruno` ("GET pra listar os webhooks de um customer"). Caminho: Proposta deste FDD (não decidido na reunião), [RFC-QA-05](RFC.md#questões-em-aberto).
- Headers: `Authorization: Bearer <jwt>`.
- Query: `page` (padrão 1) e `pageSize` (1 a 100, padrão 20), como `listCustomersQuerySchema`. Resposta no formato `paginated()` de `src/shared/http/response.ts`. Sem `secret`.

Request:
```http
GET /api/v1/customers/7b1e9c2a-4f0d-4c1e-9a37-2d6f1b8e5a10/webhooks?page=1&pageSize=20
Authorization: Bearer eyJhbGciOi...
```

Response `200 OK`:
```json
{
  "data": [
    {
      "id": "c3a8f5d2-91b4-4e6a-8f0c-5d2e7a1b9c44",
      "customerId": "7b1e9c2a-4f0d-4c1e-9a37-2d6f1b8e5a10",
      "url": "https://hooks.cliente.example/pedidos",
      "statuses": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-12-07T13:05:12.345Z",
      "updatedAt": "2026-12-07T13:05:12.345Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

| Status | Quando |
|---|---|
| 200 | Lista (pode ser vazia) |
| 400 `VALIDATION_ERROR` | `customerId` não é UUID ou paginação inválida |
| 401 `UNAUTHORIZED` | Sem token ou token inválido |
| 404 `NOT_FOUND` | Customer inexistente |

### FDD-CONTRATO-03: editar webhook

- Origem: `[09:33] Bruno` ("PATCH pra editar"). Caminho: Proposta deste FDD (não decidido na reunião).
- Headers: `Authorization: Bearer <jwt>`, `Content-Type: application/json`.
- Corpo parcial: `url`, `statuses`, `active` (mesmas regras do cadastro). `customerId` e `secret` não são editáveis (secret só por FDD-CONTRATO-05).
- Semântica: vale para eventos futuros. Eventos já na outbox mantêm o snapshot e o destino; se o webhook for desativado, as linhas pendentes vão para a DLQ com `WEBHOOK_INACTIVE` quando o worker as pegar ([ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md), consequência do filtro na inserção).

Request:
```http
PATCH /api/v1/webhooks/c3a8f5d2-91b4-4e6a-8f0c-5d2e7a1b9c44
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{ "statuses": ["PAID", "SHIPPED", "DELIVERED", "CANCELLED"] }
```

Response `200 OK`:
```json
{
  "id": "c3a8f5d2-91b4-4e6a-8f0c-5d2e7a1b9c44",
  "customerId": "7b1e9c2a-4f0d-4c1e-9a37-2d6f1b8e5a10",
  "url": "https://hooks.cliente.example/pedidos",
  "statuses": ["PAID", "SHIPPED", "DELIVERED", "CANCELLED"],
  "active": true,
  "createdAt": "2026-12-07T13:05:12.345Z",
  "updatedAt": "2026-12-07T14:20:03.101Z"
}
```

| Status | Quando |
|---|---|
| 200 | Atualizado; sem `secret` |
| 400 `VALIDATION_ERROR` | Corpo fora do schema ou vazio |
| 400 `WEBHOOK_INVALID_URL` | Nova URL sem `https` |
| 401 `UNAUTHORIZED` | Sem token ou token inválido |
| 404 `WEBHOOK_NOT_FOUND` | Webhook inexistente |

### FDD-CONTRATO-04: remover webhook

- Origem: `[09:33] Bruno` ("DELETE pra remover"). Caminho: Proposta deste FDD (não decidido na reunião).
- Headers: `Authorization: Bearer <jwt>`.
- Semântica (Proposta deste FDD (não decidido na reunião)): remoção física; as linhas pendentes da outbox e o histórico de entregas desse webhook saem junto (`onDelete: Cascade`); as linhas da `webhook_dead_letter` ficam como evidência (`[09:18] Diego`), sem chave estrangeira. Efeito colateral sobre linhas em processamento: ver FDD-RISK-16.

Request:
```http
DELETE /api/v1/webhooks/c3a8f5d2-91b4-4e6a-8f0c-5d2e7a1b9c44
Authorization: Bearer eyJhbGciOi...
```

Response `204 No Content` (sem corpo).

Response `404`:
```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

| Status | Quando |
|---|---|
| 204 | Removido |
| 400 `VALIDATION_ERROR` | `id` não é UUID |
| 401 `UNAUTHORIZED` | Sem token ou token inválido |
| 404 `WEBHOOK_NOT_FOUND` | Webhook inexistente |

### FDD-CONTRATO-05: rotacionar secret

- Origem: `[09:21] Sofia` ("Endpoint pro cliente conseguir pedir nova secret pela API. Quando ele rotaciona, a antiga fica válida por 24 horas em paralelo"). Caminho e corpo: Proposta deste FDD (não decidido na reunião).
- Headers: `Authorization: Bearer <jwt>`. Sem corpo.
- Semântica: gera secret nova; a atual passa para `previousSecret` com `previousSecretExpiresAt = now + 24 h`. Qual secret assina durante a janela está em aberto em [RFC-QA-07](RFC.md#questões-em-aberto) (opções A e B em FDD-CONTRATO-08). `updatedAt` registra o momento da rotação (o modelo não tem coluna própria para isso). Depois da janela, a antiga deixa de ser usada e é apagada no primeiro envio ou rotação seguinte.
- Proposta deste FDD (não decidido na reunião): nova rotação dentro da janela é recusada com 409, para nunca haver mais de duas secrets válidas (o modelo de `[09:21] Sofia`). Item para a revisão de segurança (`[09:46] Sofia`).

Request:
```http
POST /api/v1/webhooks/c3a8f5d2-91b4-4e6a-8f0c-5d2e7a1b9c44/rotate-secret
Authorization: Bearer eyJhbGciOi...
```

Response `200 OK`:
```json
{
  "id": "c3a8f5d2-91b4-4e6a-8f0c-5d2e7a1b9c44",
  "secret": "4d6e8f0a1b2c3d4e5f60718293a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2",
  "previousSecretExpiresAt": "2026-12-08T15:00:00.000Z",
  "updatedAt": "2026-12-07T15:00:00.000Z"
}
```

Response `409`:
```json
{
  "error": {
    "code": "WEBHOOK_SECRET_ROTATION_IN_PROGRESS",
    "message": "Previous secret is still valid until 2026-12-08T15:00:00.000Z",
    "details": { "previousSecretExpiresAt": "2026-12-08T15:00:00.000Z" }
  }
}
```

| Status | Quando |
|---|---|
| 200 | Rotacionada; corpo com a nova `secret` |
| 400 `VALIDATION_ERROR` | `id` não é UUID |
| 401 `UNAUTHORIZED` | Sem token ou token inválido |
| 404 `WEBHOOK_NOT_FOUND` | Webhook inexistente |
| 409 `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` | Já existe secret antiga dentro das 24 h |

### FDD-CONTRATO-06: histórico de entregas

- Origem: `[09:34] Marcos` ("os últimos 100 webhooks que vocês mandaram pra mim, sucesso/falha, payload, response, tempo de resposta. GET /webhooks/:id/deliveries"). Caminho literal com o prefixo `/api/v1`.
- Headers: `Authorization: Bearer <jwt>`.
- Semântica: os 100 itens mais recentes desse webhook, do mais novo para o mais antigo. Proposta deste FDD (não decidido na reunião): Marcos fala em "últimos 100 webhooks que vocês mandaram" (`[09:34] Marcos`); este FDD conta cada tentativa (inicial ou retentativa) como um item, porque sucesso/falha e tempo de resposta são de cada envio. Sem paginação: o limite de 100 é o que a reunião fixou, por isso não usa `paginated()`. `requestPayload` é o corpo exato enviado; `responseBody` é truncado para caber na coluna (Proposta deste FDD (não decidido na reunião)).

Request:
```http
GET /api/v1/webhooks/c3a8f5d2-91b4-4e6a-8f0c-5d2e7a1b9c44/deliveries
Authorization: Bearer eyJhbGciOi...
```

Response `200 OK`:
```json
{
  "data": [
    {
      "id": "e1f2a3b4-c5d6-4e7f-8a9b-0c1d2e3f4a5b",
      "eventId": "0f8b6c1e-3d2a-4b5c-9e7f-1a2b3c4d5e6f",
      "attempt": 2,
      "success": true,
      "responseStatus": 200,
      "durationMs": 184,
      "errorCode": null,
      "requestPayload": "{\"event_id\":\"0f8b6c1e-3d2a-4b5c-9e7f-1a2b3c4d5e6f\",\"event_type\":\"order.status_changed\",...}",
      "responseBody": "{\"received\":true}",
      "createdAt": "2026-12-07T13:07:15.020Z"
    },
    {
      "id": "a9b8c7d6-e5f4-4a3b-2c1d-0e9f8a7b6c5d",
      "eventId": "0f8b6c1e-3d2a-4b5c-9e7f-1a2b3c4d5e6f",
      "attempt": 1,
      "success": false,
      "responseStatus": null,
      "durationMs": 10000,
      "errorCode": "WEBHOOK_DELIVERY_TIMEOUT",
      "requestPayload": "{\"event_id\":\"0f8b6c1e-3d2a-4b5c-9e7f-1a2b3c4d5e6f\",\"event_type\":\"order.status_changed\",...}",
      "responseBody": null,
      "createdAt": "2026-12-07T13:06:05.002Z"
    }
  ]
}
```

| Status | Quando |
|---|---|
| 200 | Até 100 itens (pode ser vazio) |
| 400 `VALIDATION_ERROR` | `id` não é UUID |
| 401 `UNAUTHORIZED` | Sem token ou token inválido |
| 404 `WEBHOOK_NOT_FOUND` | Webhook inexistente |

### FDD-CONTRATO-07: replay de item da DLQ

- Origem: `[09:18] Diego` e `[09:35] Diego` ("POST /admin/webhooks/dead-letter/:id/replay"), role `ADMIN` e auditoria em `[09:36] Sofia`, `requireRole` em `[09:36] Larissa`. Caminho literal com o prefixo `/api/v1`. Hoje não existe rota `/admin` em `src/routes/index.ts`; ela nasce aqui.
- Headers: `Authorization: Bearer <jwt de ADMIN>`. Sem corpo.
- Semântica: recoloca o evento na outbox como `PENDING` com o mesmo `eventId` e o mesmo payload ([RFC-QA-09](RFC.md#questões-em-aberto)), registra quem fez e responde `202` porque a entrega é assíncrona (Proposta deste FDD (não decidido na reunião) para o status e o corpo).

Request:
```http
POST /api/v1/admin/webhooks/dead-letter/5a4b3c2d-1e0f-4a9b-8c7d-6e5f4a3b2c1d/replay
Authorization: Bearer eyJhbGciOi...
```

Response `202 Accepted`:
```json
{
  "deadLetterId": "5a4b3c2d-1e0f-4a9b-8c7d-6e5f4a3b2c1d",
  "outboxId": "8d7c6b5a-4f3e-4d2c-9b1a-0f9e8d7c6b5a",
  "eventId": "0f8b6c1e-3d2a-4b5c-9e7f-1a2b3c4d5e6f",
  "webhookId": "c3a8f5d2-91b4-4e6a-8f0c-5d2e7a1b9c44",
  "status": "PENDING",
  "replayedAt": "2026-12-08T09:12:40.500Z",
  "replayedById": "2b4d6f8a-0c1e-4a3b-9d5f-7e9a1c3b5d7f"
}
```

Response `403`:
```json
{ "error": { "code": "FORBIDDEN", "message": "Insufficient permissions" } }
```

| Status | Quando |
|---|---|
| 202 | Evento recolocado na outbox |
| 400 `VALIDATION_ERROR` | `id` não é UUID |
| 401 `UNAUTHORIZED` | Sem token ou token inválido |
| 403 `FORBIDDEN` | Usuário autenticado sem role `ADMIN` (`requireRole`) |
| 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND` | Item da DLQ inexistente |
| 409 `WEBHOOK_ALREADY_REPLAYED` | Item já reprocessado |
| 422 `WEBHOOK_INACTIVE` | Webhook de destino removido ou desativado |

### FDD-CONTRATO-08: requisição enviada ao cliente

- Origem: payload em `[09:43] Diego` (enxuto, sem items, `[09:44] Bruno`); headers em `[09:44] Diego` e `[09:44] Sofia`; HMAC-SHA256 sobre o corpo em `[09:22] Sofia`.
- Método: `POST` para a `url` cadastrada (Proposta deste FDD (não decidido na reunião): a reunião não disse o verbo; POST é o único compatível com corpo JSON de notificação).

| Header | Valor | Origem |
|---|---|---|
| `Content-Type` | `application/json` | `[09:44] Diego` |
| `X-Event-Id` | UUID do evento; igual em retentativas e replay | `[09:25] Diego`, [RFC-QA-09](RFC.md#questões-em-aberto) |
| `X-Webhook-Id` | id do cadastro que gerou o envio | `[09:44] Sofia` |
| `X-Timestamp` | Momento deste envio, ISO 8601 UTC (formato: Proposta deste FDD (não decidido na reunião)) | `[09:44] Diego` |
| `X-Signature` | HMAC-SHA256 dos bytes do corpo, em hex minúsculo, sem prefixo (formato: Proposta deste FDD (não decidido na reunião)) | `[09:20] Sofia`, `[09:22] Sofia` |

Corpo (snake_case, campos de `[09:43] Diego`). A lista falada é aberta ("e os campos básicos da order tipo total_cents"); Proposta deste FDD (não decidido na reunião): fechar em `total_cents`, sem outros campos da order, até o time confirmar:
```http
POST /pedidos HTTP/1.1
Host: hooks.cliente.example
Content-Type: application/json
X-Event-Id: 0f8b6c1e-3d2a-4b5c-9e7f-1a2b3c4d5e6f
X-Webhook-Id: c3a8f5d2-91b4-4e6a-8f0c-5d2e7a1b9c44
X-Timestamp: 2026-12-07T13:06:05.002Z
X-Signature: 5d41402abc4b2a76b9719d911017c592ae2f3c7e8b1d0a9f6e5c4b3a2918f7e6

{
  "event_id": "0f8b6c1e-3d2a-4b5c-9e7f-1a2b3c4d5e6f",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-07T13:06:03.871Z",
  "order_id": "1c2d3e4f-5a6b-4c7d-8e9f-0a1b2c3d4e5f",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "7b1e9c2a-4f0d-4c1e-9a37-2d6f1b8e5a10",
  "total_cents": 15900
}
```

Semântica:
- `timestamp` do corpo = momento da mudança, gravado no snapshot; `X-Timestamp` = momento deste envio, muda a cada tentativa.
- `order_number` no formato real `ORD-000123` (`reserveOrderNumber` em `src/modules/orders/order.service.ts`); status com os valores do enum `OrderStatus` de `prisma/schema.prisma`.
- Resposta esperada do cliente: qualquer 2xx em até 10 s (`[09:42] Diego`); o corpo da resposta é ignorado, só guardado no histórico.
- Assinatura durante as 24 h de rotação: em aberto em [RFC-QA-07](RFC.md#questões-em-aberto). Em `[09:44] Diego` o header é "X-Signature com o HMAC", no singular. Duas opções, ambas Proposta deste FDD (não decidido na reunião):
  - Opção A: `X-Signature: <hex com a secret nova>,<hex com a secret antiga>`; o cliente aceita se qualquer uma bater. Muda o header para lista durante a janela.
  - Opção B: um valor só, assinado com a secret antiga até o fim das 24 h e com a nova depois. Mantém o header singular; o cliente troca a secret de verificação no fim da janela (ou aceita as duas perto dela).
  - Fora da janela, um único valor nas duas opções. O worker implementa a que RFC-QA-07 fechar.
- `X-Timestamp` fica fora do cálculo da assinatura, que é "sobre o corpo do request" (`[09:22] Sofia`); decisão em [RFC-QA-12](RFC.md#questões-em-aberto) (ver Riscos).

Verificação no cliente: HMAC-SHA256 do corpo cru com a secret, comparado com `X-Signature`, e dedup por `X-Event-Id`; o passo a passo vai para o portal do desenvolvedor (`[09:26] Marcos`).

## Matriz de erros

Decisão: [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md), [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)

Achados do código que moldam a matriz (código fixo de `NotFoundError`, classes base que aceitam código, Zod sempre como `VALIDATION_ERROR`): ver [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md#achados-no-código-que-delimitam-a-decisão). Ação aqui: classes próprias para `WEBHOOK_NOT_FOUND` e `WEBHOOK_DEAD_LETTER_NOT_FOUND`.

`WEBHOOK_INVALID_URL`, os dois caminhos reais:
- (a) Pôr o `.refine` de https no schema que o `validate` da rota aplica: sai `400 VALIDATION_ERROR` com `details[].path = "url"`, porque `src/middlewares/validate.middleware.ts` converte todo `ZodError` em `ValidationError`. O código `WEBHOOK_INVALID_URL` de `[09:28] Bruno` nunca aparece.
- (b) A regra https fica num schema Zod do próprio módulo (arquivo novo `webhook.schemas.ts`), por exemplo um schema de URL com `z.string().url().refine((u) => new URL(u).protocol === 'https:')`. O `validate` da rota checa só o formato da URL. O service chama `safeParse` desse schema e, se falhar, lança `WebhookInvalidUrlError` (estende `BadRequestError`, 400, `WEBHOOK_INVALID_URL`).
- Proposta deste FDD (não decidido na reunião): **(b)**. A regra continua sendo validação no schema Zod, como dito em `[09:23] Sofia` ("é só uma validação no schema Zod"); só o código de erro é que sai do service, para entregar o `WEBHOOK_INVALID_URL` de `[09:28] Bruno` sem alterar o middleware de validação. Item para a revisão de segurança (`[09:46] Sofia`).

Erros da API (HTTP).

Códigos do módulo (`WEBHOOK_*`):

| Código | HTTP | Quando ocorre | Classe | Origem |
|---|---|---|---|---|
| `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente em 03, 04, 05, 06 | `WebhookNotFoundError extends AppError` (nova) | `[09:28] Bruno` (literal) |
| `WEBHOOK_INVALID_URL` | 400 | URL sem https no cadastro ou na edição | `WebhookInvalidUrlError extends BadRequestError` (nova) | `[09:28] Bruno` (literal), `[09:23] Sofia` |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Item da DLQ inexistente no replay | `WebhookDeadLetterNotFoundError extends AppError` (nova) | Proposta deste FDD (não decidido na reunião); necessidade: `[09:35] Diego` |
| `WEBHOOK_ALREADY_REPLAYED` | 409 | Replay de item já reprocessado | `ConflictError` com código | Proposta deste FDD (não decidido na reunião); necessidade: `[09:36] Sofia` (auditoria) |
| `WEBHOOK_INACTIVE` | 422 | Replay para webhook removido ou desativado | `UnprocessableEntityError` com código | Proposta deste FDD (não decidido na reunião); necessidade: `[09:21] Bruno` (estado ativo) |
| `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` | 409 | Rotação com secret antiga ainda nas 24 h | `ConflictError` com código | Proposta deste FDD (não decidido na reunião); necessidade: `[09:21] Sofia` |

Códigos herdados da infraestrutura existente (o módulo não cria nada; eles saem como já saem hoje):

| Código | HTTP | Quando ocorre no módulo | Classe ou tratamento | Arquivo de origem |
|---|---|---|---|---|
| `VALIDATION_ERROR` | 400 | Corpo, query ou path fora do schema (URL malformada, `statuses` vazio ou com `PENDING`, id não UUID) | `ValidationError` | `src/shared/errors/http-errors.ts`, lançado por `src/middlewares/validate.middleware.ts` |
| `UNAUTHORIZED` | 401 | Sem token ou token inválido | `UnauthorizedError` | `src/shared/errors/http-errors.ts`, lançado por `authenticate` em `src/middlewares/auth.middleware.ts` |
| `FORBIDDEN` | 403 | Replay sem role `ADMIN` (`[09:36] Sofia`) | `ForbiddenError` | `src/shared/errors/http-errors.ts`, lançado por `requireRole` em `src/middlewares/auth.middleware.ts` |
| `NOT_FOUND` | 404 | Customer inexistente em 01 e 02 | `NotFoundError('Customer')`, código fixo (mesmo uso em `create` de `src/modules/orders/order.service.ts`) | `src/shared/errors/http-errors.ts` |
| `CONFLICT` | 409 | Violação de chave única não prevista (ex.: `@@unique([eventId, webhookId])` da outbox) | Prisma `P2002` | `src/middlewares/error.middleware.ts` |
| `INTERNAL_SERVER_ERROR` | 500 | Falha ao gravar na outbox dentro de `changeStatus` (rollback, `[09:40] Bruno`) | não tratado, cai no 500 do middleware | `src/middlewares/error.middleware.ts` |

Erros do worker (não são HTTP da API; vão para `lastError` da outbox, `errorCode` do histórico e `failureReason` da DLQ):

| Código | Quando ocorre | Retentável | Efeito | Origem |
|---|---|---|---|---|
| `WEBHOOK_DELIVERY_TIMEOUT` | Cliente não respondeu em 10 s | Sim | Retry | `[09:42] Diego` |
| `WEBHOOK_DELIVERY_FAILED` | Resposta fora de 2xx (inclui 3xx) | Sim | Retry | Proposta deste FDD (não decidido na reunião); necessidade: `[09:15] Diego` |
| `WEBHOOK_CONNECTION_ERROR` | DNS, conexão recusada, falha de TLS | Sim | Retry | Proposta deste FDD (não decidido na reunião); necessidade: `[09:14] Larissa` (cliente offline) |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | Corpo acima de 64 KB | Não | DLQ direto, sem HTTP; não trunca | `[09:23] Sofia`, `[09:24] Larissa` |
| `WEBHOOK_SECRET_REQUIRED` | Registro sem secret no momento de assinar | Não | DLQ direto, sem HTTP | Código citado em `[09:28] Bruno`; como a secret é gerada pela plataforma (`[09:31] Marcos`), o caso não ocorre no fluxo normal. Proposta deste FDD (não decidido na reunião): invariante defensiva no worker (registro sem secret) → DLQ |
| `WEBHOOK_INACTIVE` | Webhook removido ou desativado com evento pendente | Não | DLQ direto | Proposta deste FDD (não decidido na reunião); lacuna do [ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) |
| `WEBHOOK_RETRIES_EXHAUSTED` | Envio inicial + 5 retentativas falharam | Não | DLQ, com o último código em `failureDetail` | `[09:15] Diego`, [RFC-QA-06](RFC.md#questões-em-aberto) |

- As classes novas entram em `src/shared/errors/http-errors.ts` e são reexportadas em `src/shared/errors/index.ts`, onde estão as de pedidos. O middleware de erro as serializa sem mudança (`[09:29] Bruno`).
- Os códigos do worker são constantes de string no módulo; não estendem `AppError` porque não passam pelo middleware HTTP ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md), consequência negativa).

## Estratégias de resiliência

Decisão: [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md), [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)

| ID | Mecanismo | Valor | Implementação | Origem |
|---|---|---|---|---|
| FDD-RES-01 | Timeout HTTP | 10 segundos | `AbortSignal.timeout(10000)` no `fetch`; estourou = `WEBHOOK_DELIVERY_TIMEOUT`, retry | `[09:42] Diego` |
| FDD-RES-02 | Retentativas | 5, após o envio inicial (6 envios no máximo) | contador `attempts` na outbox | `[09:17] Larissa`; leitura em [RFC-QA-06](RFC.md#questões-em-aberto) |
| FDD-RES-03 | Backoff | 1 min / 5 min / 30 min / 2 h / 12 h (total 14 h 36 min, "quase 15 h") | `nextAttemptAt = now + BACKOFF[attempts - 1]` | `[09:17] Diego` |
| FDD-RES-04 | DLQ | tabela `webhook_dead_letter` com payload, motivo e timestamp | transação: insere na DLQ e remove da outbox | `[09:18] Diego` |
| FDD-RES-05 | Replay manual | `ADMIN`, auditado | FDD-CONTRATO-07 | `[09:18] Diego`, `[09:36] Sofia` |
| FDD-RES-06 | Erro não retentável | payload > 64 KB, sem secret, webhook inativo | DLQ direto, sem HTTP | `[09:24] Larissa`; demais: Proposta deste FDD (não decidido na reunião) |
| FDD-RES-07 | Queda do worker | linhas `PROCESSING` voltam a `PENDING` na partida | reenvio possível, coberto pelo at-least-once | Proposta deste FDD (não decidido na reunião); `[09:24] Diego` |
| FDD-RES-08 | Queda do banco | ciclo loga `webhook_poll_failed` e tenta no próximo | processo não cai | Proposta deste FDD (não decidido na reunião) |
| FDD-RES-09 | Queda da API | worker continua; eventos já gravados seguem saindo | processo separado | `[09:11] Diego` |
| FDD-RES-10 | Duplicidade | cliente deduplica por `X-Event-Id` | `eventId` gerado na inserção e preservado | `[09:25] Diego` |

Fallback:
- **Não existe fallback automático.** O único "fallback" citado na reunião é o e-mail ao cliente, adiado para a próxima fase (`[09:37] Larissa`, `[09:48] Larissa`, [RFC-QA-02](RFC.md#questões-em-aberto)).
- O caminho de exceção é DLQ + replay manual por um ADMIN.
- Sem circuit breaker nem jitter: a reunião não pediu.

## Observabilidade

Decisão: [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) (mesmo logger, nada novo, `[09:29] Bruno`)

O projeto não tem biblioteca de métricas nem de tracing (`package.json`: só `pino` e `pino-http` na parte de observabilidade). Tudo abaixo usa o Pino existente e consultas às tabelas, sem dependência nova.

### Métricas

Derivadas do que a reunião pede para medir, obtidas por consulta SQL às tabelas (nomes de `webhooks` e `webhook_deliveries` são proposta, ver modelo de dados) e pelos campos dos logs:

| ID | Métrica | Como obter | Por que medir |
|---|---|---|---|
| FDD-OBS-01 | Latência mudança → início do primeiro envio | `webhook_deliveries.startedAt` da tentativa 1 menos `createdAt` do evento na `webhook_outbox` (início do envio, não o fim: o tempo de resposta do cliente fica em FDD-OBS-05); o mesmo valor sai no campo `latencyMs` do log `webhook_delivery_succeeded` | Meta abaixo de 10 segundos, `[09:02] Marcos` |
| FDD-OBS-02 | Eventos pendentes | `count(*)` em `webhook_outbox` com `status IN ('PENDING','FAILED')`; idade do mais antigo `PENDING` | Saúde do worker único, `[09:12] Diego`, [RFC-QA-03](RFC.md#questões-em-aberto) |
| FDD-OBS-03 | Tamanho da DLQ | `count(*)` em `webhook_dead_letter` com `replayedAt IS NULL`, por `failureReason` | Base para replay e para a decisão sobre e-mail, `[09:37] Larissa` ("depois que a gente medir o impacto") |
| FDD-OBS-04 | Taxa de sucesso e falha | `webhook_deliveries` agrupado por `webhookId` e por `success`, por dia | Visão do histórico pedido em `[09:34] Marcos` |
| FDD-OBS-05 | Tempo de resposta do cliente | média e máximo de `durationMs` por webhook | Campo pedido em `[09:34] Marcos`; clientes perto de 10 s |
| FDD-OBS-06 | Envios por customer por minuto | `webhook_deliveries` junto com `webhooks`, agrupado por `customerId` e minuto | Insumo para decidir rate limiting, `[09:38] Diego`, `[09:39] Diego`, [RFC-QA-01](RFC.md#questões-em-aberto) |

Exemplo (envios por customer por minuto):
```sql
SELECT w.customerId, DATE_FORMAT(d.createdAt, '%Y-%m-%d %H:%i') AS minuto, COUNT(*) AS envios
FROM webhook_deliveries d
JOIN webhooks w ON w.id = d.webhookId
WHERE d.createdAt >= NOW() - INTERVAL 1 DAY
GROUP BY w.customerId, minuto
ORDER BY envios DESC
LIMIT 20;
```

Sem limiar de alerta: a reunião não definiu nenhum, e e-mail de aviso está fora de escopo.

### Logs

Logger Pino de `src/shared/logger/index.ts`, mensagens em snake_case como as existentes (`server_started`, `http_request`, `shutdown_initiated`). O worker usa `logger.child({ component: 'webhook-worker' })` para separar as linhas no mesmo `service` (Proposta deste FDD (não decidido na reunião)).

| ID | Evento | Processo | Nível | Campos | Origem |
|---|---|---|---|---|---|
| FDD-OBS-07 | `worker_started` / `worker_stopped` | worker | info | `pollIntervalMs`, `batchSize`, `signal` | molde de `src/server.ts` |
| FDD-OBS-08 | `webhook_orphans_recovered` | worker | warn | `count` | recuperação de `PROCESSING` |
| FDD-OBS-09 | `webhook_delivery_succeeded` | worker | info | `eventId`, `webhookId`, `orderId`, `attempt`, `responseStatus`, `durationMs`, `latencyMs` | `[09:34] Marcos` |
| FDD-OBS-10 | `webhook_delivery_failed` | worker | warn | os acima + `errorCode`, `nextAttemptAt` | `[09:15] Diego` |
| FDD-OBS-11 | `webhook_moved_to_dead_letter` | worker | error | `eventId`, `webhookId`, `orderId`, `failureReason`, `attempts` | `[09:18] Diego` |
| FDD-OBS-12 | `webhook_poll_failed` | worker | error | `err` | resiliência |
| FDD-OBS-13 | `webhook_created` / `webhook_updated` / `webhook_deleted` | API | info | `webhookId`, `customerId`, `userId`, `requestId` | Proposta deste FDD (não decidido na reunião), ligada a [RFC-QA-04](RFC.md#questões-em-aberto): registrar quem configurou enquanto o CRUD é aberto (`[09:37] Sofia`) |
| FDD-OBS-14 | `webhook_secret_rotated` | API | info | `webhookId`, `userId`, `requestId`, `previousSecretExpiresAt` | Proposta deste FDD (não decidido na reunião), ligada a [RFC-QA-04](RFC.md#questões-em-aberto); rotação de `[09:21] Sofia` |
| FDD-OBS-15 | `webhook_dead_letter_replayed` | API | info | `deadLetterId`, `eventId`, `webhookId`, `userId`, `requestId` | auditoria, `[09:36] Sofia` |

Cuidados:
- **Nunca logar secret nem assinatura** (`[09:22] Diego`; lacuna do `redact` em [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)). Proposta deste FDD (não decidido na reunião): acrescentar `'*.secret'`, `'*.previousSecret'` e `'*.signature'` a `redactPaths` de `src/shared/logger/index.ts`.
- Não logar o payload inteiro nem o corpo da resposta do cliente; eles ficam no histórico de entregas, acessível pelo FDD-CONTRATO-06.
- O registro durável da auditoria do replay é a coluna `replayedById` da DLQ; o log é a segunda via.

### Tracing

**FDD-OBS-16** Correlação sem tracing distribuído:
- Não há tracing distribuído no projeto, e este FDD não introduz um.
- Correlação ponta a ponta por identificadores que já existem ou nascem com a feature:
  1. `X-Request-Id`, gerado ou propagado por `src/middlewares/request-logger.middleware.ts`, aparece no log `http_request` do `PATCH /api/v1/orders/:id/status` (o caminho tem o id do pedido).
  2. `orderId` liga essa requisição às linhas da outbox; cada linha tem o `eventId`.
  3. `eventId` liga a outbox ao histórico de entregas, aos logs `webhook_delivery_*` e à DLQ.
  4. `X-Event-Id` e `X-Webhook-Id` chegam ao cliente, que pode citá-los num chamado de suporte (`[09:44] Sofia`).
- Proposta deste FDD (não decidido na reunião), para depois: gravar o `requestId` na outbox exigiria mudar a assinatura de `publishWebhookEvent` de `[09:41] Bruno`; por isso fica fora.

## Integração com o sistema existente

Decisão: [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md), [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md)

| ID | Caminho real | O que faz hoje | Como o módulo de webhooks se integra |
|---|---|---|---|
| FDD-INT-01 | `src/modules/orders/order.service.ts` | `changeStatus` abre `this.prisma.$transaction`, valida a transição, mexe no estoque, faz `tx.order.update` e `tx.orderStatusHistory.create`; tipo `TxClient = Prisma.TransactionClient` | Logo após `orderStatusHistory.create`, chama `publishWebhookEvent(tx, order, from, to)` com o mesmo `tx` (`[09:40] Bruno`, `[09:41] Bruno`). O construtor de `OrderService` não muda: nada de repository injetado (`[09:41] Diego`). `create` e `delete` não chamam a função ([RFC-QA-11](RFC.md#questões-em-aberto)) |
| FDD-INT-02 | `src/modules/orders/order.status.ts` | Mapa `transitions` e `canTransition`; nenhuma transição leva a `PENDING` | Só transições válidas chegam a `publishWebhookEvent`. O schema de `statuses` aceita `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED` e recusa `PENDING` |
| FDD-INT-03 | `src/shared/errors/http-errors.ts` | `NotFoundError` com código fixo; `BadRequestError`, `ConflictError`, `UnprocessableEntityError` aceitam código; todas estendem `AppError(message, statusCode, errorCode, details)` de `app-error.ts` | Classes novas `WebhookNotFoundError`, `WebhookDeadLetterNotFoundError` (estendem `AppError`) e `WebhookInvalidUrlError` (estende `BadRequestError`), reexportadas em `src/shared/errors/index.ts`; os 409/422 usam as classes com código (`[09:28] Bruno`, `[09:29] Larissa`) |
| FDD-INT-04 | `src/middlewares/error.middleware.ts` | Converte `AppError`, `ZodError` e Prisma `P2002`/`P2025` em `{ error: { code, message, details } }` | Sem mudança: serializa os `WEBHOOK_*` da API (`[09:29] Bruno`). Não cobre o worker, que trata e loga os próprios erros |
| FDD-INT-05 | `src/middlewares/validate.middleware.ts` | `validate({ body, query, params })` converte todo `ZodError` em `ValidationError` (`VALIDATION_ERROR`); os schemas de `src/modules/orders/order.schemas.ts` usam `z.nativeEnum(OrderStatus)` e `z.string().uuid()` | Schemas do módulo novo no mesmo molde; `statuses` com `z.array(z.nativeEnum(OrderStatus))`; a regra https fica num schema Zod do módulo, aplicado pelo service com `safeParse` (caminho (b) da Matriz de erros) |
| FDD-INT-06 | `src/middlewares/auth.middleware.ts` | `authenticate` (JWT com `sub`, `email`, `role`) e `requireRole(...roles)`; hoje o único uso de `requireRole('ADMIN')` é `src/modules/users/user.routes.ts` | Router do CRUD usa `router.use(authenticate)` como `src/modules/customers/customer.routes.ts`; router admin usa `authenticate, requireRole('ADMIN')` (`[09:36] Larissa`). O JWT não tem customer (`[09:32] Larissa`: "passado no body ou no path"); Proposta deste FDD (não decidido na reunião), ligada a [RFC-QA-05](RFC.md#questões-em-aberto): `customerId` no path |
| FDD-INT-07 | `src/shared/logger/index.ts` | Pino com `redact` e `base.service`; `src/middlewares/request-logger.middleware.ts` gera `X-Request-Id` e loga `http_request` com `userId` | Mesmo `logger` na API e no worker (`[09:29] Bruno`); `redactPaths` ampliado com `secret`/`signature` (Proposta deste FDD (não decidido na reunião)); `req.id` e `req.user.id` entram nos logs de auditoria |
| FDD-INT-08 | `src/server.ts` | Entry-point: `buildApp`, `listen`, SIGINT/SIGTERM com `prisma.$disconnect()`; o `package.json` tem os scripts `dev`, `start`, `test`, entre outros (`build`, `db:migrate`...) | Novo entry-point do worker no mesmo molde, sem `buildApp`/`listen`. Script `npm run worker` dito em `[09:11] Larissa`; Proposta deste FDD (não decidido na reunião) para o conteúdo: `worker` = `node --env-file=.env dist/worker.js` (análogo ao `start`) e `worker:dev` = o mesmo `tsx watch --env-file=.env` do `dev`, apontando para o novo `worker.ts` (FDD-NOVO-01) em vez de `src/server.ts` |
| FDD-INT-09 | `src/config/database.ts` | `createPrismaClient()` e singleton `prisma`; lê `env` de `src/config/env.ts`, que encerra o processo se faltar variável obrigatória | Worker importa o singleton `prisma`, como `src/server.ts`; por ser outro processo, a instância já é própria, com a mesma `DATABASE_URL` (`[09:30] Bruno`). Não chama `createPrismaClient()` de novo. `env.ts` não muda; como o worker o importa, exige as mesmas variáveis da API (inclusive `JWT_SECRET`) |
| FDD-INT-10 | `src/app.ts` | `buildControllers` monta repository → service → controller; `app.use('/api/v1', buildApiRouter(...))`, com um `router.use` por módulo em `src/routes/index.ts` | `buildControllers` monta o controller de webhooks; o tipo `Controllers` ganha `webhooks`; `buildApiRouter` ganha `router.use('/customers/:customerId/webhooks', ...)` (registrado **antes** de `/customers`, router com `mergeParams: true`), `router.use('/webhooks', ...)` e `router.use('/admin/webhooks', ...)` |
| FDD-INT-11 | `prisma/schema.prisma` | Modelos com `id String @id @default(uuid()) @db.Char(36)`, colunas camelCase, `@@map` snake_case, `@@index`; enum `OrderStatus` | Ganha o enum `WebhookOutboxStatus` e os 4 modelos abaixo; `Customer` ganha a relação `webhooks Webhook[]`. Nova migration em `prisma/migrations/` via `npm run db:migrate` |
| FDD-INT-12 | `tests/setup.ts` | `beforeEach` apaga as tabelas com `deleteMany`; `tests/orders.test.ts` testa transição e estoque com supertest; `tests/helpers/factories.ts` tem `bootstrapAuthenticatedUser(role)` e `createTestCustomer` | `setup.ts` passa a apagar `webhookDelivery`, `webhookOutbox`, `webhookDeadLetter` e `webhook`, para isolar os testes (`webhook_dead_letter` não tem FK e não sai em cascata); teste de atomicidade no padrão de `orders.test.ts`; testes de replay com `bootstrapAuthenticatedUser('ADMIN')` e `'OPERATOR'` |

### Arquivos a criar (não existem no repositório)

| ID | Diretório existente | Novo arquivo | Conteúdo | Origem |
|---|---|---|---|---|
| FDD-NOVO-01 | `src/` | `worker.ts` | Entry-point do worker | `[09:11] Larissa`, `[09:28] Bruno` |
| FDD-NOVO-02 | `src/modules/` | pasta `webhooks` | Módulo novo | `[09:27] Bruno` |
| FDD-NOVO-03 | `src/modules/` (dentro da pasta `webhooks`) | `webhook.routes.ts` | Três routers: por customer, por id e admin | `[09:27] Bruno` |
| FDD-NOVO-04 | `src/modules/` (dentro da pasta `webhooks`) | `webhook.controller.ts` | Handlers dos contratos 01 a 07 | `[09:27] Bruno` |
| FDD-NOVO-05 | `src/modules/` (dentro da pasta `webhooks`) | `webhook.service.ts` | Regras de cadastro, https, rotação, deliveries, replay | `[09:27] Bruno` |
| FDD-NOVO-06 | `src/modules/` (dentro da pasta `webhooks`) | `webhook.repository.ts` | Acesso Prisma às 4 tabelas | `[09:27] Bruno` |
| FDD-NOVO-07 | `src/modules/` (dentro da pasta `webhooks`) | `webhook.schemas.ts` | Schemas Zod, inclusive o da URL com `.refine` de https (caminho (b) da Matriz de erros) | `[09:27] Bruno`, `[09:23] Sofia` |
| FDD-NOVO-08 | `src/modules/` (dentro da pasta `webhooks`) | `webhook.worker.ts` | Loop de polling, envio, retry, DLQ. Nome escolhido entre os dois de `[09:28] Bruno`: Proposta deste FDD (não decidido na reunião) | `[09:28] Bruno` |
| FDD-NOVO-09 | `src/modules/` (dentro da pasta `webhooks`) | `webhook.publisher.ts` | `publishWebhookEvent` (nome do arquivo: Proposta deste FDD (não decidido na reunião)) | `[09:41] Bruno` |
| FDD-NOVO-10 | `src/modules/` (dentro da pasta `webhooks`) | `webhook.signature.ts` | Geração de secret e HMAC com `node:crypto` (Proposta deste FDD (não decidido na reunião)) | `[09:22] Sofia` |
| FDD-NOVO-11 | `prisma/migrations/` | pasta da nova migration (nome gerado pelo Prisma) | Tabelas novas | `[09:06] Diego`, `[09:18] Diego` |
| FDD-NOVO-12 | `tests/` | `webhooks.test.ts` | CRUD, rotação, deliveries, replay | `[09:46] Larissa` ("testes ponta a ponta") |
| FDD-NOVO-13 | `tests/` | `webhook-worker.test.ts` | Envio, assinatura, timeout, backoff, DLQ, atomicidade | `[09:46] Larissa` |

### Modelo de dados

`webhook_outbox` e `webhook_dead_letter` são nomes ditos (`[09:06] Diego`, `[09:18] Diego`). `webhooks` e `webhook_deliveries` e todos os campos são Proposta deste FDD (não decidido na reunião). IDs UUID `Char(36)` como o resto do schema (`[09:51] Larissa`). O payload é guardado como texto já renderizado (`[09:52] Larissa`), em `MediumText`: o `Text` do MySQL para em 65.535 bytes e um payload acima do limite faria a inserção falhar dentro da transação, derrubando a mudança de status; com `MediumText` ele entra e o worker o recusa.

```prisma
// Proposta deste FDD (não decidido na reunião)
// FDD-DADOS-01
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  FAILED
  DELIVERED
}

// FDD-DADOS-02
model Webhook {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  statuses                Json
  secret                  String    @db.VarChar(64)
  previousSecret          String?   @db.VarChar(64)
  previousSecretExpiresAt DateTime?
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer   Customer          @relation(fields: [customerId], references: [id], onDelete: Cascade)
  outbox     WebhookOutbox[]
  deliveries WebhookDelivery[]

  @@index([customerId])
  @@map("webhooks")
}

// FDD-DADOS-03
model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36)
  eventId       String              @db.Char(36)
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)
  eventType     String              @db.VarChar(64)
  payload       String              @db.MediumText
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  lastError     String?             @db.VarChar(64)
  lockedAt      DateTime?
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  webhook Webhook @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@unique([eventId, webhookId])
  @@index([status, createdAt])
  @@index([status, nextAttemptAt])
  @@map("webhook_outbox")
}

// FDD-DADOS-04
model WebhookDeadLetter {
  id            String    @id @default(uuid()) @db.Char(36)
  outboxId      String    @db.Char(36)
  eventId       String    @db.Char(36)
  webhookId     String    @db.Char(36)
  orderId       String    @db.Char(36)
  payload       String    @db.MediumText
  failureReason String    @db.VarChar(64)
  failureDetail String?   @db.Text
  attempts      Int
  failedAt      DateTime  @default(now())
  replayedAt    DateTime?
  replayedById  String?   @db.Char(36)

  @@index([failedAt])
  @@index([webhookId])
  @@map("webhook_dead_letter")
}

// FDD-DADOS-05
model WebhookDelivery {
  id             String   @id @default(uuid()) @db.Char(36)
  webhookId      String   @db.Char(36)
  outboxId       String   @db.Char(36)
  eventId        String   @db.Char(36)
  attempt        Int
  success        Boolean
  responseStatus Int?
  errorCode      String?  @db.VarChar(64)
  requestPayload String   @db.MediumText
  responseBody   String?  @db.Text
  startedAt      DateTime
  durationMs     Int
  createdAt      DateTime @default(now())

  webhook Webhook @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([webhookId, createdAt])
  @@map("webhook_deliveries")
}
```

- `@@index([status, createdAt])` é o índice de `[09:08] Diego`; `[status, nextAttemptAt]` serve à busca de retentativas vencidas.
- `orderId` sem chave estrangeira: o snapshot é autossuficiente ([ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)) e um pedido CANCELLED excluído não apaga o evento já gerado.
- `startedAt` em `webhook_deliveries` marca o início do envio HTTP; é a ponta final da latência de FDD-OBS-01 e FDD-CA-05 (`[09:02] Marcos`). `createdAt` é o momento da gravação, depois da resposta.
- `webhook_dead_letter` sem chave estrangeira para o webhook: a evidência sobrevive à remoção (`[09:18] Diego`).
- `secret` em texto recuperável: o HMAC exige o valor no momento de assinar. Cifrar em repouso é item da revisão de segurança (`[09:46] Sofia`); lacuna registrada no [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md).

## Dependências e compatibilidade

Decisão: [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md), [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md)

Dependências: nenhuma nova no `package.json` (Proposta deste FDD (não decidido na reunião), derivada de "reuso máximo", `[09:30] Larissa`).

| ID | Necessidade | Atendida por | Origem |
|---|---|---|---|
| FDD-DEP-01 | Cliente HTTP com timeout | `fetch` e `AbortSignal.timeout` nativos; `engines.node >= 20` no `package.json` | `[09:30] Larissa` (reuso máximo; proposta derivada) |
| FDD-DEP-02 | HMAC-SHA256 e geração de secret | `node:crypto` (`createHmac`, `randomBytes`) | `[09:20] Sofia` |
| FDD-DEP-03 | UUID do evento | `uuid` 11.0.3, já usado em `src/middlewares/request-logger.middleware.ts` | `[09:25] Diego` |
| FDD-DEP-04 | Validação | `zod` 3.23.8 | `[09:23] Sofia`, `[09:30] Larissa` |
| FDD-DEP-05 | Logs | `pino` 9.5.0 | `[09:29] Bruno` |
| FDD-DEP-06 | Banco e ORM | MySQL 8.0 (`docker-compose.yml`), Prisma 5.22.0 (client e CLI, já no `package.json`) | `[09:07] Diego`, `[09:11] Bruno` |
| FDD-DEP-07 | Testes | `vitest` 2.1.4 e `supertest` 7.0.0, configuração de `vitest.config.ts` (`fileParallelism: false`) | `[09:46] Larissa` |

Dependências fora do código:
- **FDD-DEP-08** Revisão de segurança da Sofia, pelo menos 2 dias úteis antes do deploy, sobre HMAC e geração de secret (`[09:46] Sofia`), dentro das 3 sprints (`[09:47] Larissa`).
- **FDD-DEP-09** Documentação de integração e deduplicação no portal do desenvolvedor, com o algoritmo de verificação de FDD-CONTRATO-08 (`[09:26] Marcos`, `[09:40] Marcos`).
- **FDD-DEP-10** O worker precisa estar rodando em cada ambiente. Quem supervisiona e reinicia o processo não foi discutido (lacuna do [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)).

Compatibilidade:
- API existente: nenhuma rota muda de contrato. `PATCH /api/v1/orders/:id/status` devolve o mesmo corpo; o único comportamento novo é poder falhar com 500 se a gravação na outbox falhar (rollback, `[09:40] Bruno`).
- Banco: migration só aditiva (4 tabelas, 1 enum, relação nova em `Customer`); nenhuma coluna existente muda.
- Testes existentes: continuam passando sem webhooks cadastrados, porque sem webhook interessado nada é inserido. A FK não impede o `deleteMany` de `customer` (no modelo proposto, `webhooks`, `webhook_outbox` e `webhook_deliveries` saem em cascata, `onDelete: Cascade`); mesmo assim `tests/setup.ts` limpa as tabelas novas explicitamente para isolar os testes, e `webhook_dead_letter`, sem FK, só sai assim.
- Contrato com o cliente: o payload não tem campo de versão (não foi dito); mudança futura de formato deve ser aditiva, e eventos já na outbox saem no formato antigo (snapshot, [ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)).
- Deploy (Proposta deste FDD (não decidido na reunião)): aplicar a migration antes de subir a API nova; subir o worker depois da API (sem worker, eventos só acumulam como `PENDING`, sem perda).

## Critérios de aceite técnicos

Cada critério vira teste automatizado em `tests/` (vitest + supertest, no padrão de `tests/orders.test.ts`), exceto os marcados como processo.

| ID | Critério | Verificação | Origem |
|---|---|---|---|
| FDD-CA-01 | `changeStatus` com webhook interessado grava 1 linha `PENDING` na outbox por webhook, na mesma transação | Teste: após `PATCH /api/v1/orders/:id/status`, linha com `eventId`, `webhookId`, payload esperado | `[09:40] Bruno` |
| FDD-CA-02 | Falha ao gravar na outbox desfaz a mudança de status e o histórico | Teste: forçar erro em `publishWebhookEvent`; status e `order_status_history` inalterados | `[09:40] Bruno`, `[09:41] Diego` |
| FDD-CA-03 | Sem webhook interessado no `toStatus`, nenhuma linha é inserida | Teste com `statuses: ["DELIVERED"]` e transição para `PAID` | `[09:34] Bruno` |
| FDD-CA-04 | Payload tem os campos de FDD-CONTRATO-08 e não muda se o pedido mudar depois. Os 9 campos do exemplo valem enquanto a proposta de fechar a lista em `total_cents` não for revista | Teste: comparar chaves; alterar o pedido e reler a outbox | `[09:43] Diego`, `[09:52] Larissa` |
| FDD-CA-05 | Worker envia evento pendente em menos de 10 s após o commit, com polling de 2 s | Teste com servidor HTTP local; medir do `createdAt` da outbox até o `startedAt` (início do envio) da tentativa 1 | `[09:02] Marcos`, `[09:09] Diego` |
| FDD-CA-06 | `X-Signature` = HMAC-SHA256 hex do corpo com a secret; os 5 headers presentes | Teste: servidor local recalcula a assinatura | `[09:22] Sofia`, `[09:44] Diego`, `[09:44] Sofia` |
| FDD-CA-07 | Resposta após 10 s conta como falha e agenda retentativa para +1 min | Teste com servidor que atrasa; checar `attempts = 1`, `status = FAILED`, `nextAttemptAt` | `[09:42] Diego` |
| FDD-CA-08 | Sequência 1m/5m/30m/2h/12h e DLQ após envio inicial + 5 retentativas | Teste com relógio controlado; 6 linhas no histórico; linha na DLQ com `WEBHOOK_RETRIES_EXHAUSTED`; removida da outbox | `[09:17] Larissa`, [RFC-QA-06](RFC.md#questões-em-aberto) |
| FDD-CA-09 | Corpo acima de 64 KB vai para a DLQ sem chamada HTTP | Teste com payload inflado direto na outbox | `[09:24] Larissa` |
| FDD-CA-10 | Condicional à proposta de FDD-CONTRATO-07 e a [RFC-QA-09](RFC.md#questões-em-aberto). Replay por `ADMIN` responde 202, cria linha `PENDING` com o mesmo `eventId` e grava `replayedById`; `OPERATOR` recebe 403 | Teste com `bootstrapAuthenticatedUser('ADMIN')` e `('OPERATOR')` | `[09:36] Sofia`, `[09:36] Larissa` |
| FDD-CA-11 | Segue a proposta (b) da Matriz de erros (Proposta deste FDD (não decidido na reunião)). URL http recusada com 400 `WEBHOOK_INVALID_URL`; URL malformada com 400 `VALIDATION_ERROR` | Teste em FDD-CONTRATO-01 e 03 | `[09:23] Sofia`, `[09:28] Bruno` |
| FDD-CA-12 | Secret só nas respostas de 01 e 05; ausente em 02, 03 e nos logs | Teste de resposta e teste do logger com `redact` | `[09:31] Marcos`, `[09:22] Diego` |
| FDD-CA-13 | Condicional à decisão de [RFC-QA-07](RFC.md#questões-em-aberto). Opção A: durante 24 h após a rotação, `X-Signature` traz duas assinaturas e depois uma. Opção B: um valor, com a secret antiga até 24 h e com a nova depois | Teste com relógio controlado, para a opção escolhida | `[09:21] Sofia`, [RFC-QA-07](RFC.md#questões-em-aberto) |
| FDD-CA-14 | `GET /api/v1/webhooks/:id/deliveries` devolve no máximo 100 itens, do mais novo ao mais antigo (item = tentativa, proposta de FDD-CONTRATO-06) | Teste com 101 tentativas | `[09:34] Marcos` |
| FDD-CA-15 | Condicional à proposta de recuperação de órfãs (FDD-FLUXO-02, passo 2). Worker reiniciado devolve linhas `PROCESSING` para `PENDING` e as entrega | Teste do passo de recuperação | `[09:24] Diego` |
| FDD-CA-16 | Erros `WEBHOOK_*` da API saem no formato `{ error: { code, message, details } }` | Teste de 404 `WEBHOOK_NOT_FOUND` | `[09:29] Bruno` |
| FDD-CA-17 | Nenhuma dependência nova no `package.json` (Proposta deste FDD (não decidido na reunião), derivada de "reuso máximo") | Revisão do diff (processo) | `[09:30] Larissa` |
| FDD-CA-18 | Revisão de segurança concluída antes do deploy | Processo: 2 dias úteis da Sofia sobre HMAC e geração de secret | `[09:46] Sofia` |

## Riscos e mitigação

Riscos de produto, descritos no [PRD](PRD.md#riscos-e-mitigação) e não repetidos aqui; ao lado, onde este FDD implementa a mitigação técnica:
- PRD-RISK-01 (prazo da Atlas contra 3 sprints): exclusões técnicas em Escopo e exclusões; ordem de entrega da estimativa (`[09:46] Larissa`).
- PRD-RISK-02 (cliente sem dedup processa duas vezes): `X-Event-Id` estável, inclusive no replay (FDD-CONTRATO-08, [RFC-QA-09](RFC.md#questões-em-aberto)); FDD-DEP-09.
- PRD-RISK-04 (cadastro aberto, sem vínculo `User` ↔ `Customer` em `prisma/schema.prisma`): logs FDD-OBS-13 e FDD-OBS-14 com `userId` ([RFC-QA-04](RFC.md#questões-em-aberto)).
- PRD-RISK-05 (cliente fora por mais de ~15 h): FDD-FLUXO-04, FDD-FLUXO-05 e FDD-OBS-03.
- PRD-RISK-06 (rajada sem rate limiting): FDD-OBS-06 ([RFC-QA-01](RFC.md#questões-em-aberto)).

Riscos técnicos:

| ID | Risco | Origem | Mitigação |
|---|---|---|---|
| FDD-RISK-01 | Falha na outbox bloqueia a mudança de status, operação central de pedidos (lado técnico de PRD-RISK-07) | `[09:40] Bruno` (aceito: pior seria status sem evento) | Função curta e sem I/O externo; payload em `MediumText` para não estourar coluna; FDD-CA-01 e FDD-CA-02 |
| FDD-RISK-02 | Transação de `changeStatus`, já "pesada", ganha leitura de webhooks e inserção | `[09:04] Bruno` | Índice `[customerId]` em `webhooks`; um `findMany` e um `createMany` por mudança |
| FDD-RISK-04 | Evento posterior do mesmo pedido chega antes durante um retry | `[09:12] Diego`, [RFC-QA-10](RFC.md#questões-em-aberto) | `from_status`, `to_status` e `timestamp` no payload; decisão pendente no RFC |
| FDD-RISK-05 | Worker único limita a vazão; fila cresce em pico | `[09:12] Diego`, [RFC-QA-03](RFC.md#questões-em-aberto) | Métrica de pendentes e idade do mais antigo; escala com partição por pedido fica para depois (`[09:13] Diego`) |
| FDD-RISK-06 | `X-Timestamp` fora da assinatura não impede replay de uma requisição capturada | `[09:44] Diego`, [RFC-QA-12](RFC.md#questões-em-aberto) | Cliente deduplica por `X-Event-Id`; decisão sobre assinar o timestamp no RFC e na revisão de segurança |
| FDD-RISK-07 | Vazamento de secret em log, nosso ou do cliente (lado técnico de PRD-RISK-03) | `[09:22] Diego` | `redact` ampliado com `secret`/`signature`; secret só em 01 e 05; rotação com 24 h de convivência |
| FDD-RISK-08 | Secret guardada de forma recuperável no banco | consequência do HMAC, [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) | Item explícito da revisão da Sofia (`[09:46] Sofia`) |
| FDD-RISK-12 | Tabelas crescem sem limite (outbox entregue, histórico de entregas) | `[09:08] Diego` (arquivamento fora do escopo) | Contagens periódicas pelas consultas de Métricas; arquivamento em feature própria |
| FDD-RISK-13 | Worker parado sem ninguém perceber | lacuna do [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) | Idade do `PENDING` mais antigo como sinal; supervisão do processo a definir com o time |
| FDD-RISK-14 | URL cadastrada apontando para endereço interno da rede (SSRF) | Lacuna levantada na redação; não discutida na reunião | Item para a revisão de segurança (`[09:46] Sofia`); este FDD não propõe solução |
| FDD-RISK-16 | `DELETE` de webhook (FDD-CONTRATO-04) apaga em cascata linhas da outbox que o worker está processando; ao gravar o histórico e atualizar a outbox (FDD-FLUXO-02, passo 5.7), o worker falha por chave estrangeira ou linha inexistente e só loga `webhook_poll_failed`, sem histórico nem DLQ, mesmo que o HTTP já tenha saído | Achado da redação: interação entre o `onDelete: Cascade` proposto e o worker; não discutido na reunião | A decidir com o time. Alternativa, Proposta deste FDD (não decidido na reunião): desativação lógica no `DELETE` (`active = false`), e as linhas pendentes vão para a DLQ com `WEBHOOK_INACTIVE` pelo caminho já previsto em FDD-FLUXO-02, passo 5.1 |

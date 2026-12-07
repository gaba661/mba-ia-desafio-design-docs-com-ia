# ADR-006: Reuso dos padrões existentes do projeto

- Data do registro: 2026-12-07 (reunião: quinta-feira, data não informada na transcrição)
- Decisores: Bruno (proposta em `[09:27] Bruno`, `[09:28] Bruno`, `[09:30] Bruno`, `[09:41] Bruno`), Larissa (fechamento em `[09:30] Larissa`, `[09:36] Larissa`, `[09:51] Larissa`), Diego (`[09:41] Diego`), Sofia (role ADMIN em `[09:36] Sofia`); confirmado no resumo de `[09:48] Larissa`
- Relacionados: [ADR-001](ADR-001-outbox-transacional-no-mysql.md) (relatesTo), [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md) (relatesTo), [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) (relatesTo), [ADR-007](ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) (relatesTo)

## Status

Aceito. Fechado em `[09:30] Larissa` ("Decisão: reuso máximo do que já existe") e reafirmado no resumo final (`[09:48] Larissa`), sem objeção (`[09:49] Diego`, `[09:49] Bruno`). O tipo do ID foi fechado depois do resumo, em `[09:51] Larissa`.

## Contexto

- O projeto já tem um padrão claro: cada domínio é um módulo em `src/modules/` com controller, service, repository, routes e schemas (`[09:27] Bruno`). Exemplo real: `src/modules/orders/`.
- Erros seguem uma classe base, `AppError(message, statusCode, errorCode, details)`, em `src/shared/errors/app-error.ts`, e classes específicas com código próprio, como `InvalidStatusTransitionError` e `InsufficientStockError`, em `src/shared/errors/http-errors.ts` (`[09:28] Bruno`).
- `src/middlewares/error.middleware.ts` converte `AppError`, `ZodError` e erros conhecidos do Prisma (`P2002`, `P2025`) no corpo de erro padrão (`[09:29] Bruno`).
- O logger é Pino, em `src/shared/logger/index.ts`, usado no projeto inteiro (`[09:29] Bruno`).
- `src/middlewares/auth.middleware.ts` já oferece `authenticate` e `requireRole(...roles)`, com as roles `ADMIN` e `OPERATOR`.
- `src/config/database.ts` expõe a fábrica `createPrismaClient()` e um singleton `prisma` por processo.
- Em `prisma/schema.prisma`, toda entidade usa ID UUID (`@default(uuid())`, `Char(36)`); a única exceção é o contador `OrderNumberSequence`, que não é entidade de negócio.
- A feature traz duas peças novas: o módulo de webhooks e o worker em processo separado ([ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)).

## Direcionadores da decisão

- Time pequeno e prazo de 3 sprints (`[09:07] Diego`, `[09:46] Larissa`).
- Não acrescentar nada novo à stack: "Não vamos botar nada novo" (`[09:29] Bruno`); mesmo banco, mesma stack (`[09:11] Diego`).
- "Webhook fica como módulo igual aos outros" (`[09:30] Larissa`).
- Manter a garantia transacional da outbox sem acoplar o `OrderService` ao módulo novo ([ADR-001](ADR-001-outbox-transacional-no-mysql.md), `[09:41] Diego`).

## Decisão

- **Módulo:** novo módulo `webhooks`, a criar dentro de `src/modules/`, no mesmo padrão controller/service/repository/routes/schemas (`[09:27] Bruno`). A lógica do worker fica num arquivo dentro do módulo; o nome não foi fechado na reunião (`[09:28] Bruno`). O entry-point do worker é um arquivo novo, ao lado do entry-point atual da API (`[09:11] Larissa`).
- **Erros:** classes estendendo `AppError`, com códigos prefixados `WEBHOOK_` (exemplos citados: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) (`[09:28] Bruno`, `[09:29] Larissa`).
- **Logs e tratamento de erro HTTP:** mesmo logger Pino e mesmo middleware de erro, sem mudança neles (`[09:29] Bruno`).
- **Autorização do replay da DLQ:** `requireRole('ADMIN')`, reaproveitando o que já existe (`[09:36] Sofia`, `[09:36] Larissa`).
- **Banco no worker:** o worker usa um PrismaClient próprio, apontando para a mesma `DATABASE_URL`, porque é outro processo Node (`[09:30] Bruno`); na proposta do [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), é o singleton `prisma` carregado no processo do worker.
- **Integração com pedidos:** uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)` recebe o client da transação corrente, e o `changeStatus` do `OrderService` a chama (`[09:41] Bruno`, `[09:41] Diego`).
- **IDs:** UUID nas tabelas novas, como o resto do projeto (`[09:51] Larissa`).

### Achados no código que delimitam a decisão

- `NotFoundError` tem código fixo `NOT_FOUND` (`src/shared/errors/http-errors.ts`): `WEBHOOK_NOT_FOUND` e os demais códigos `WEBHOOK_` pedidos por Bruno (`[09:28] Bruno`) exigem classes novas estendendo `AppError`, no molde de `InvalidStatusTransitionError`.
- Erro de schema Zod que passa pelo `validate` da rota sai como `VALIDATION_ERROR` (`src/middlewares/validate.middleware.ts`), então a recusa de URL http "no schema Zod" (`[09:23] Sofia`) não gera por si só o `WEBHOOK_INVALID_URL` que Bruno quer (`[09:28] Bruno`). Proposta derivada do código, não dita na reunião: a regra https fica num schema Zod do módulo, com `.refine`; o `validate` da rota checa só o formato da URL; o service chama `safeParse` desse schema e, se falhar, lança o erro `WEBHOOK_INVALID_URL`. Assim a validação fica no schema Zod e o código de erro segue o padrão de Bruno. Detalhe no [FDD](../FDD.md).

## Alternativas Consideradas

1. ADR-006-ALT-01: **Injetar o repository de webhook inteiro no `OrderService`.** Levantada por `[09:41] Bruno` ("passar um repository do webhook pro OrderService"). Descartada em `[09:41] Diego`: "função pura recebendo o tx. Não precisa injetar repository inteiro". Hoje o construtor recebe só o repository de pedidos e o PrismaClient (`src/modules/orders/`).
2. ADR-006-ALT-02: **ID auto incremental na outbox.** Levantada como pergunta por `[09:51] Diego`. Descartada por `[09:51] Larissa`: "UUID, segue o padrão do resto do projeto. Tudo é uuid".
3. ADR-006-ALT-03: **Worker usar o mesmo PrismaClient da API.** Levantada como pergunta por `[09:29] Diego`. Descartada por `[09:30] Bruno`: "Separado. PrismaClient é por processo". Interpretação: o "mesmo Prisma client" de `[09:11] Bruno` vale como mesma stack; prevalece a fala posterior e mais específica de `[09:30] Bruno`.

## Consequências

### Positivas

- Nenhuma dependência nova: erros, logs, validação e autorização já existem (`[09:29] Bruno`, `[09:30] Larissa`).
- Erros `WEBHOOK_*` saem no mesmo formato de corpo dos demais, pelo middleware atual (`[09:29] Bruno`, `src/middlewares/error.middleware.ts`).
- O `OrderService` não ganha dependência de construtor; só passa o `tx` que já tem na transação (`[09:41] Diego`).
- "Webhook fica como módulo igual aos outros" (`[09:30] Larissa`), no mesmo molde de `src/modules/orders/`.

### Negativas

- **ADR-006-CONS-01** Reusar não é só importar: os códigos `WEBHOOK_` pedem classes de erro novas e o código da URL inválida não sai do schema Zod (ver Achados no código).
- **ADR-006-CONS-02** O middleware de erro só atende requisições HTTP. Falhas no worker não passam por ele e precisam ser tratadas e logadas no próprio worker (consequência derivada de `src/middlewares/error.middleware.ts` e de [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)).
- **ADR-006-CONS-03** A lista de `redact` do logger não inclui `secret`. Reusar o Pino "sem nada novo" não dispensa ampliar essa lista para não vazar a secret de [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) (consequência derivada de `src/shared/logger/index.ts`).
- **ADR-006-CONS-04** Dois processos significam duas instâncias de PrismaClient, cada uma com seu pool, contra o mesmo MySQL (consequência derivada de `[09:30] Bruno`). [LACUNA: limite de conexões do banco e tamanho do pool do worker não foram discutidos]
- **ADR-006-CONS-05** UUID não é sequencial: a ordem de processamento da outbox depende da data de criação, não do ID (consequência derivada; ordem por criação em `[09:12] Diego`).

### Trade-off

- **ADR-006-CONS-06** Troca-se liberdade de desenho no módulo novo por consistência e velocidade num time pequeno (`[09:30] Larissa`: "reuso máximo do que já existe"). O custo vem do código, não da reunião: o `NotFoundError` de `src/shared/errors/http-errors.ts` tem código fixo e `src/middlewares/validate.middleware.ts` devolve código genérico, então manter os códigos `WEBHOOK_` que Bruno quer, como `WEBHOOK_INVALID_URL` (`[09:28] Bruno`), exige classes novas dentro do padrão `AppError`.

## Referências

- Falas: `[09:11] Larissa`, `[09:11] Bruno`, `[09:11] Diego`, `[09:23] Sofia`, `[09:27] Bruno`, `[09:28] Bruno`, `[09:29] Larissa`, `[09:29] Bruno`, `[09:29] Diego`, `[09:30] Bruno`, `[09:30] Larissa`, `[09:36] Sofia`, `[09:36] Larissa`, `[09:41] Bruno`, `[09:41] Diego`, `[09:48] Larissa`, `[09:51] Diego`, `[09:51] Larissa`.
- Código: ADR-006-COD-01 `src/modules/orders/` (módulo de referência), ADR-006-COD-02 `src/shared/errors/app-error.ts`, ADR-006-COD-03 `src/shared/errors/http-errors.ts`, ADR-006-COD-04 `src/middlewares/error.middleware.ts`, ADR-006-COD-05 `src/middlewares/validate.middleware.ts`, ADR-006-COD-06 `src/middlewares/auth.middleware.ts`, ADR-006-COD-07 `src/shared/logger/index.ts`, ADR-006-COD-08 `src/config/database.ts`, ADR-006-COD-09 `prisma/schema.prisma`.
- ADRs: [ADR-001](ADR-001-outbox-transacional-no-mysql.md), [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md), [ADR-007](ADR-007-snapshot-do-payload-e-filtro-na-insercao.md).

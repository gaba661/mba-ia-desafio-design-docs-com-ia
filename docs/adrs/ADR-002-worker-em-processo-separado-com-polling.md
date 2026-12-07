# ADR-002: Worker em processo separado com polling

- Data do registro: 2026-12-07 (reunião: quinta-feira, data não informada na transcrição)
- Decisores: Diego (proposta em `[09:09] Diego` e `[09:11] Diego`), Larissa (fechamento do polling em `[09:10] Larissa` e da limitação de ordenação em `[09:13] Larissa`), Bruno (mesmo banco e PrismaClient próprio em `[09:11] Bruno` e `[09:30] Bruno`), Marcos (aceite da latência em `[09:10] Marcos`); confirmado no resumo de `[09:48] Larissa`
- Relacionados: [ADR-001](ADR-001-outbox-transacional-no-mysql.md) (dependsOn)

## Status

Aceito. Decisão fechada em `[09:10] Larissa` ("Vamos registrar isso como uma decisão. Worker em polling, 2s"), complementada em `[09:11] Diego` (processo separado) e `[09:13] Larissa` (limitação de ordenação), e reafirmada no resumo de `[09:48] Larissa` ("Worker separado em polling de 2 segundos").

## Contexto

- Com a outbox do [ADR-001](ADR-001-outbox-transacional-no-mysql.md), os eventos ficam gravados no MySQL e alguém precisa lê-los e disparar as chamadas HTTP (`[09:06] Diego`, `[09:08] Larissa`: "como o worker lê isso?").
- A meta de produto é notificar abaixo de 10 segundos (`[09:02] Marcos`).
- O banco é MySQL (`prisma/schema.prisma`), que não tem listener nativo equivalente ao NOTIFY/LISTEN do Postgres (`[09:09] Diego`).
- Hoje o projeto tem um único entry-point, `src/server.ts`: monta a app com `buildApp`, sobe o HTTP com `listen` e, em SIGINT/SIGTERM, fecha o servidor e chama `prisma.$disconnect()`.
- `src/config/database.ts` expõe `createPrismaClient()` e um singleton `prisma`; a `DATABASE_URL` é validada em `src/config/env.ts`.
- Bruno perguntou se a tabela não ficaria lenta com acúmulo de eventos (`[09:07] Bruno`); a resposta foi índice em status e data de criação e leitura em lote pequeno (`[09:08] Diego`).

## Direcionadores da decisão

- Latência abaixo de 10 segundos (`[09:02] Marcos`).
- O envio não pode depender do ciclo de vida da API: "se a API reinicia, perde o worker" (`[09:11] Diego`).
- Mesma stack e mesmo banco (`[09:11] Bruno`, `[09:11] Diego`).
- Time pequeno, sem infraestrutura nova (`[09:07] Diego`).
- Ordem dos eventos de um mesmo pedido chegando certa ao cliente (pergunta de `[09:12] Larissa`).

## Decisão

- O worker roda como processo Node separado da API, nunca dentro da mesma instância (`[09:11] Diego`).
- Ele ganha um novo entry-point, a criar ao lado de `src/server.ts` e no mesmo molde, com um script próprio de `npm run` no `package.json` (`[09:11] Larissa`).
- Usa o mesmo banco e a mesma `DATABASE_URL`, mas com instância própria de PrismaClient, porque é outro processo Node (`[09:30] Bruno`). Proposta derivada do código, não dita na reunião: o worker importa o singleton `prisma` de `src/config/database.ts`, sem chamar `createPrismaClient()` de novo; como o módulo é carregado em cada processo, o worker já ganha a sua própria instância. O reuso dos padrões está no [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md).
- Leitura por polling em loop a cada 2 segundos: busca os eventos pendentes mais antigos, processa e marca (`[09:09] Diego`), lendo em lote pequeno (`[09:08] Diego`).
- Um único worker em execução, processando na ordem de criação dos eventos na outbox (`[09:12] Diego`).
- Limitação aceita: a ordenação é implícita por pedido e só vale enquanto houver um único worker; não há garantia de ordenação global (`[09:12] Diego`, `[09:13] Larissa`).
- Retentativas e DLQ ficam no [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md).

## Alternativas Consideradas

### ADR-002-ALT-01: Trigger do banco ou LISTEN/NOTIFY, para ser mais reativo

- O que era: em vez de consultar periodicamente, o banco avisaria o worker quando entrasse evento novo.
- Quem levantou: `[09:09] Bruno`; descartado por `[09:09] Diego`.
- Por que caiu:
  - MySQL não tem listener nativo como o NOTIFY/LISTEN do Postgres (`[09:09] Diego`).
  - Trigger existe, mas só executa SQL e não notifica processo externo; avisar o worker exigiria improvisar algo como escrever em arquivo ou chamar um endpoint, o que "fica esquisito" (`[09:09] Diego`).
  - Polling de 2 segundos já atende "abaixo de 10 segundos" (`[09:09] Diego`, `[09:10] Marcos`).

### ADR-002-ALT-02: Worker dentro do processo da API

- O que era: rodar o loop de envio na mesma instância que serve o HTTP.
- Quem levantou e descartou: `[09:11] Diego`, aceito por `[09:11] Bruno` e `[09:11] Larissa`.
- Por que caiu: se a API reinicia, perde o worker (`[09:11] Diego`). "Mesmo banco, mesma stack. Só não pode ser o mesmo processo" (`[09:11] Diego`).

### ADR-002-ALT-03: Vários workers em paralelo (adiado, não descartado)

- O que era: escalar horizontalmente o processamento da outbox.
- Quem levantou: `[09:12] Diego` (como risco), `[09:13] Bruno` (pergunta sobre escalar).
- Por que ficou para depois:
  - Com vários workers em paralelo perde-se a garantia de ordem (`[09:12] Diego`).
  - Seria preciso particionar por pedido ou usar lock pessimista, e isso é "problema do futuro, não agora" (`[09:13] Diego`).
  - Os clientes nunca pediram ordenação global, só querem saber se cada pedido mudou (`[09:14] Marcos`).

## Consequências

### Positivas

- O envio sobrevive a reinícios da API, porque roda em outro processo (`[09:11] Diego`).
- Polling de 2 segundos deixa folga para a meta de abaixo de 10 segundos (`[09:09] Diego`, `[09:10] Marcos`).
- Nada de infraestrutura ou tecnologia nova: mesmo MySQL, mesmo Prisma, mesma stack (`[09:11] Bruno`, `[09:11] Diego`).
- Com um único worker, o cliente recebe os eventos de cada pedido na ordem em que aconteceram (`[09:12] Diego`), que é o que os clientes precisam (`[09:14] Marcos`).
- O entry-point novo segue um molde que já existe (`src/server.ts`), sem padrão novo de inicialização (`[09:11] Larissa`).

### Negativas

- **ADR-002-CONS-01** O polling acrescenta até ~2 s entre o commit da mudança de status e o início do envio; a reunião aceitou isso (`[09:10] Larissa`).
- **ADR-002-CONS-02** O worker consulta o banco a cada 2 segundos mesmo sem eventos pendentes; a carga depende do índice e do lote pequeno (consequência derivada de `[09:09] Diego` e `[09:08] Diego`).
- **ADR-002-CONS-03** Um único worker limita a vazão e impede escalar horizontalmente sem perder a ordem (`[09:12] Diego`).
- **ADR-002-CONS-04** Ordenação só por pedido e só enquanto houver um único worker; não há ordenação global (`[09:13] Larissa`).
- **ADR-002-CONS-05** Mais um processo para subir e manter rodando em cada ambiente, com seu próprio pool de conexões no mesmo MySQL (`[09:11] Diego`, `[09:30] Bruno`).
- **ADR-002-CONS-06** [LACUNA: a reunião não discutiu como a ordem por pedido convive com as retentativas do [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md); um evento à espera de nova tentativa pode ser ultrapassado por um evento posterior do mesmo pedido?]
- **ADR-002-CONS-07** [LACUNA: a reunião não disse o que acontece com um evento em "processando" se o worker cair no meio do envio, nem quem reinicia o processo do worker]

### Trade-off

- **ADR-002-CONS-08** Troca-se reatividade imediata e escala horizontal por simplicidade operacional e ordem por pedido: polling sobre o MySQL existente, em um único processo separado da API. A latência extra de até ~2 s cabe na meta de abaixo de 10 segundos, e a escala com vários workers foi registrada como limitação conhecida para decidir depois (`[09:10] Larissa`, `[09:13] Diego`, `[09:13] Larissa`).

## Referências

- Falas: `[09:02] Marcos`, `[09:07] Bruno`, `[09:08] Diego`, `[09:08] Larissa`, `[09:09] Diego`, `[09:09] Bruno`, `[09:10] Marcos`, `[09:10] Larissa`, `[09:11] Diego`, `[09:11] Larissa`, `[09:11] Bruno`, `[09:12] Larissa`, `[09:12] Diego`, `[09:13] Bruno`, `[09:13] Diego`, `[09:13] Larissa`, `[09:14] Marcos`, `[09:30] Bruno`, `[09:48] Larissa`.
- Código: ADR-002-COD-01 `src/server.ts` (entry-point atual e modelo do novo), ADR-002-COD-02 `src/config/database.ts` (`createPrismaClient()` e singleton), ADR-002-COD-03 `src/config/env.ts` (`DATABASE_URL`), ADR-002-COD-04 `prisma/schema.prisma` (datasource MySQL), ADR-002-COD-05 `package.json` (scripts).
- ADRs: [ADR-001](ADR-001-outbox-transacional-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md).

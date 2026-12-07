# ADR-001: Outbox transacional no MySQL

- Data do registro: 2026-12-07 (reunião: quinta-feira, data não informada na transcrição)
- Decisores: Diego (proposta em `[09:06] Diego`), Larissa (fechamento em `[09:08] Larissa`), Bruno (ponto de integração em `[09:40] Bruno`); confirmado no resumo de `[09:48] Larissa`
- Relacionados: [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md) (relatesTo), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) (relatesTo), [ADR-007](ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) (relatesTo)

## Status

Aceito. Decisão fechada na reunião técnica em `[09:08] Larissa` ("Tá decidido então: outbox em MySQL") e reafirmada no resumo final (`[09:48] Larissa`), sem objeção (`[09:49] Diego`, `[09:49] Bruno`).

## Contexto

- Três clientes B2B querem ser notificados quando o status dos pedidos deles muda; hoje consultam a listagem de pedidos de tempos em tempos, o que deixa a integração lenta e cara (`[09:00] Marcos`).
- A notificação é só de saída, da plataforma para o cliente (`[09:02] Marcos`, `[09:03] Sofia`).
- A mudança de status acontece em `changeStatus` de `src/modules/orders/order.service.ts`, dentro de uma única `this.prisma.$transaction`: valida a transição, ajusta o estoque conforme `src/modules/orders/order.status.ts` (regras por transição: detalhe no [FDD](../FDD.md)), atualiza o pedido e grava o histórico.
- Bruno descreve essa transação como "já pesada" (`[09:04] Bruno`).
- A pergunta de abertura foi disparar de forma síncrona no service de orders ou usar fila/outbox (`[09:03] Larissa`).
- O banco do projeto é MySQL (`prisma/schema.prisma`, `provider = "mysql"`), e o `docker-compose.yml` sobe só um serviço, MySQL 8.0.

## Direcionadores da decisão

- Consistência entre mudança de status e evento: "Não pode ter caso de status mudar e evento não sair" (`[09:40] Bruno`); "Se ficar fora da transação, perde a garantia toda" (`[09:41] Diego`).
- Isolamento do cliente lento: com HTTP dentro da transação, "qualquer cliente lento vai travar mudança de status pra outros pedidos" (`[09:04] Bruno`).
- Isolamento do cliente fora do ar: com o cliente fora, a saída seria dar rollback na mudança de status do próprio pedido, e "Não dá" (`[09:04] Bruno`, segunda fala).
- Time pequeno, sem infraestrutura nova (`[09:07] Diego`).
- Meta de produto: notificação abaixo de 10 segundos (`[09:02] Marcos`).

## Decisão

- Adotar o padrão outbox no MySQL existente (`[09:06] Diego`, `[09:07] Diego`, `[09:08] Larissa`).
- Quando o status do pedido muda, um evento é gravado na tabela `webhook_outbox` dentro da mesma transação SQL que atualiza o pedido e o histórico (`[09:06] Diego`).
- O ponto de inserção é `changeStatus` em `src/modules/orders/order.service.ts`, dentro da transação já aberta (`[09:40] Bruno`).
- Se a inserção na outbox falhar, a transação inteira dá rollback: a mudança de status também não acontece (`[09:40] Bruno`).
- Se a transação principal der rollback por qualquer outro motivo, o evento some junto; se commitar, o evento está registrado (`[09:06] Diego`).
- A inserção é feita por uma função que recebe o cliente da transação atual, sem injetar um repository inteiro no `OrderService` (`[09:41] Bruno`, `[09:41] Diego`); o detalhe de reuso fica no [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md).
- O envio HTTP sai do caminho da requisição e passa a um worker separado que lê a outbox (`[09:06] Diego`); como esse worker funciona está no [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md).
- O que é gravado no evento (snapshot) e quando a linha deixa de ser inserida (filtro por status) estão no [ADR-007](ADR-007-snapshot-do-payload-e-filtro-na-insercao.md).
- Escopo: só `changeStatus`. As falas que delimitam o gatilho são "quando o status dos pedidos deles muda" (`[09:00] Marcos`) e a alteração "no método changeStatus" (`[09:40] Bruno`). A criação de pedido também grava histórico em `create` do mesmo arquivo, mas a reunião não falou dela. [LACUNA: criação de pedido gera evento? Não foi discutido na reunião]

## Alternativas Consideradas

### ADR-001-ALT-01: Envio síncrono dentro do service de orders

- O que era: fazer a chamada HTTP ao cliente dentro de `changeStatus`, no momento da mudança de status (pergunta de `[09:03] Larissa`).
- Quem levantou o descarte: `[09:04] Bruno`, com concordância de `[09:04] Larissa` e `[09:06] Diego` ("Síncrono está fora de questão").
- Por que caiu:
  - A transação de mudança de status já é pesada; uma chamada HTTP no meio faria qualquer cliente lento travar a mudança de status de outros pedidos (`[09:04] Bruno`).
  - Com o cliente fora do ar, a única saída seria rollback da mudança de status, o que não é aceitável (`[09:04] Bruno`).

### ADR-001-ALT-02: Redis Streams ou fila externa

- O que era: publicar o evento num broker como Redis Streams "ou alguma coisa parecida" (`[09:07] Larissa`).
- Quem levantou: `[09:07] Larissa`; descartado por `[09:07] Diego`.
- Por que caiu:
  - Exigiria subir mais infraestrutura (`[09:07] Larissa`).
  - "A gente é um time pequeno. Subir Redis Cluster pra isso é overengineering. Outbox no MySQL existente resolve" (`[09:07] Diego`).

## Consequências

### Positivas

- Atomicidade entre mudança de status e registro do evento: sem status mudado sem evento, e sem evento de transação desfeita (`[09:06] Diego`, `[09:40] Bruno`).
- A transação de `changeStatus` não espera resposta HTTP de cliente; cliente lento ou fora do ar deixa de afetar a mudança de status (`[09:04] Bruno`).
- Nenhuma peça de infraestrutura nova para o time subir (`[09:07] Diego`); o `docker-compose.yml` atual já tem só o MySQL e continua assim.
- O evento fica persistido no banco e pode ser lido e reprocessado pelo worker depois (`[09:06] Diego`).

### Negativas

- **ADR-001-CONS-01** Falha ao inserir na outbox derruba a mudança de status (rollback conjunto). A camada de webhooks passa a poder bloquear uma operação central de pedidos (`[09:40] Bruno`).
- **ADR-001-CONS-02** A transação que Bruno já chama de pesada (`[09:04] Bruno`) ganha mais uma escrita.
- **ADR-001-CONS-03** A entrega deixa de ser imediata: depende do ciclo do worker, que acrescenta até ~2 s ([ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), `[09:09] Diego`).
- **ADR-001-CONS-04** A tabela cresce com o volume de mudanças de status; o arquivamento das linhas entregues (cerca de 30 dias) ficou fora do escopo desta feature (`[09:08] Diego`).
- **ADR-001-CONS-05** O desempenho da leitura depende de índice e de lote pequeno (`[09:08] Diego`); detalhe no [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md).

### Trade-off

- **ADR-001-CONS-06** Troca-se entrega imediata e independência entre pedido e notificação por consistência garantida entre status e evento, usando só o MySQL que o time já opera. A reunião aceitou que um erro na outbox impeça a mudança de status, porque o contrário (status mudar sem evento) foi considerado pior (`[09:40] Bruno`, `[09:41] Diego`).

## Referências

- Falas: `[09:00] Marcos`, `[09:02] Marcos`, `[09:03] Sofia`, `[09:03] Larissa`, `[09:04] Bruno`, `[09:06] Diego`, `[09:07] Larissa`, `[09:07] Diego`, `[09:07] Bruno`, `[09:08] Diego`, `[09:08] Larissa`, `[09:40] Bruno`, `[09:41] Bruno`, `[09:41] Diego`, `[09:48] Larissa`.
- Código: ADR-001-COD-01 `src/modules/orders/order.service.ts` (`changeStatus` e `create`), ADR-001-COD-02 `src/modules/orders/order.status.ts` (regras de estoque), ADR-001-COD-03 `prisma/schema.prisma` (datasource MySQL), ADR-001-COD-04 `docker-compose.yml` (só MySQL 8.0).
- ADRs: [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md), [ADR-007](ADR-007-snapshot-do-payload-e-filtro-na-insercao.md).

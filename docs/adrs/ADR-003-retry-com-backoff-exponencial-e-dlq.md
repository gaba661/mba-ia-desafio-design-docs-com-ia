# ADR-003: Retry com backoff exponencial (envio inicial + 5 retentativas) e DLQ em tabela separada

- Data do registro: 2026-12-07 (reunião: quinta-feira, data não informada na transcrição)
- Decisores: Diego (proposta, `[09:15] Diego`, `[09:17] Diego`, `[09:18] Diego`), Larissa (fechamento, `[09:16] Larissa` e `[09:17] Larissa`), Marcos (aceite da janela, `[09:17] Marcos`), Bruno (`[09:18] Bruno`); confirmado no resumo `[09:48] Larissa` e em `[09:49] Diego`, `[09:49] Bruno`
- Relacionados: [ADR-001](ADR-001-outbox-transacional-no-mysql.md) (dependsOn), [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md) (dependsOn), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) (relatesTo)

## Status

Aceito.

## Contexto

- O evento de mudança de status fica gravado na `webhook_outbox` ([ADR-001](ADR-001-outbox-transacional-no-mysql.md)) e um worker separado faz a chamada HTTP ao cliente ([ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)).
- A pergunta aberta pela tech lead: "Se o cliente tá offline, o que a gente faz?" (`[09:14] Larissa`).
- Cliente que não responde em 10 segundos conta como falha e vai para retry (`[09:42] Diego`).
- Histórico citado na call: "Já tinha cliente nosso com indisponibilidade de duas horas em manutenção planejada" (`[09:16] Diego`).
- Para o produto, um cliente fora do ar por cerca de 15 horas "já tá com problema sério dele" (`[09:17] Marcos`).

## Direcionadores da decisão

- Sobreviver a indisponibilidades comuns do cliente, como manutenção planejada de 2 horas (`[09:16] Diego`).
- Não deixar evento "pendurado pra sempre se o cliente sumiu" (`[09:15] Diego`).
- Manter a leitura da outbox principal limpa e guardar evidência para debug e reprocessamento (`[09:18] Diego`).
- Permitir reprocessar manualmente o que falhou de vez (`[09:18] Bruno`, `[09:18] Diego`).

## Decisão

- **Retry com backoff exponencial**: "Tenta de novo depois de algum tempo, vai aumentando o intervalo, e depois de um teto de tentativas considera falha permanente e move pra DLQ" (`[09:15] Diego`).
- **Teto de 5 tentativas** (`[09:15] Diego`, `[09:16] Larissa`), lidas como 5 retentativas depois do envio inicial (ver abaixo).
- **Progressão**: 1 min, 5 min, 30 min, 2 h, 12 h. Diego: "Total de quase 15 horas entre primeira falha e última tentativa" (`[09:17] Diego`). Fechamento literal: "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h" (`[09:17] Larissa`). A soma dos intervalos dá 14 h 36 min.
- **DLQ em tabela separada** `webhook_dead_letter`, com o payload, o motivo da falha e o timestamp (`[09:18] Diego`; "DLQ persistida em tabela separada" em `[09:48] Larissa`).
- **Replay manual** por um endpoint administrativo, que recoloca o evento na outbox como pendente (`[09:18] Diego`, `[09:19] Larissa`). Exige role ADMIN, reaproveitando o `requireRole` existente (`[09:36] Sofia`, `[09:36] Larissa`), e registra quem fez o replay, para auditoria (`[09:36] Sofia`).

### Contagem das tentativas: envio inicial mais 5 retentativas

- Leitura adotada: o envio inicial não entra nas 5; são 5 retentativas, uma para cada intervalo de backoff.
- Evidência 1: contra a proposta de 3, Diego disse que "a gente retentaria três vezes em 30 minutos" (`[09:16] Diego`). Com os intervalos 1m/5m/30m, três retentativas somam 36 min, ou seja, ele contava só as retentativas.
- Evidência 2: "Total de quase 15 horas entre primeira falha e última tentativa" (`[09:17] Diego`) é a soma dos 5 intervalos (14 h 36 min); com 5 chamadas contando a primeira, só caberiam 4 intervalos.
- Pendente só a confirmação formal, porque "total 5 tentativas" (`[09:48] Larissa`) não diz se conta o envio inicial: vai para a seção Questões em aberto do [RFC](../RFC.md).

## Alternativas Consideradas

### ADR-003-ALT-01: 3 tentativas

- O que era: teto menor, "mais agressivo".
- Quem levantou: `[09:16] Bruno`.
- Por que caiu: "3 é pouco. Se o cliente teve indisponibilidade de manhã, a gente retentaria três vezes em 30 minutos e mataria" (`[09:16] Diego`). Não cobriria a manutenção planejada de 2 horas que um cliente já teve (`[09:16] Diego`).

### ADR-003-ALT-02: Retry indefinido com backoff

- O que era: tentar para sempre, só aumentando o intervalo.
- Quem levantou: `[09:15] Diego`, citando "algumas pessoas" que defendem.
- Por que caiu: "traz o problema de evento ficar pendurado pra sempre se o cliente sumiu" (`[09:15] Diego`).

### ADR-003-ALT-03: Marcar "failed" na própria outbox

- O que era: em vez de tabela separada, marcar a falha permanente na linha da `webhook_outbox`.
- Quem levantou: `[09:17] Larissa`, como pergunta ("Faz numa tabela separada ou marca como 'failed' na própria outbox?").
- Por que caiu: com a tabela separada fica "Mais limpa a leitura da outbox principal, e fica como evidence pra debug e reprocessamento" (`[09:18] Diego`); Bruno concordou (`[09:18] Bruno`).

## Consequências

### Positivas

- Uma manutenção planejada de 2 horas no cliente não perde evento: a janela de quase 15 horas cobre esse caso com folga (`[09:16] Diego`, `[09:17] Diego`).
- O retry tem fim: evento de cliente que sumiu sai da fila ativa e não fica pendurado (`[09:15] Diego`).
- A outbox principal só tem trabalho em andamento; a falha permanente fica em tabela própria, com payload e motivo, como evidência para debug (`[09:18] Diego`).
- Reprocessar é uma ação explícita, restrita a ADMIN e auditada (`[09:36] Sofia`).

### Negativas

- **ADR-003-CONS-01** Cliente que cai por mais de quase 15 horas perde a entrega automática; o evento só chega se um ADMIN fizer o replay (`[09:17] Marcos`, `[09:36] Sofia`).
- **ADR-003-CONS-02** Ninguém avisa o cliente de falhas repetidas: Marcos pediu e-mail quando o webhook "falhou 3 vezes seguidas" (`[09:37] Marcos`), e Larissa adiou para a próxima fase (`[09:37] Larissa`).
- **ADR-003-CONS-03** Cada retentativa é um reenvio do mesmo evento; somado ao timeout de 10 segundos (`[09:42] Diego`), o cliente pode receber o evento mais de uma vez e precisa deduplicar ([ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), `[09:24] Diego`).
- **ADR-003-CONS-04** Duas tabelas para manter, e o evento circula entre elas no replay (`[09:18] Diego`). O destino da linha da outbox depois que o evento vai para a DLQ não foi definido na reunião, que também listou um estado "falhou" na outbox (`[09:08] Diego`).
- **ADR-003-CONS-05** A contagem (envio inicial mais 5 retentativas) ainda depende de confirmação formal (ver a seção de contagem acima).
- Convivência entre retry e ordem por pedido: lacuna registrada no [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md).
- Se o replay mantém o `X-Event-Id` original: lacuna registrada no [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md).

### Trade-off

- **ADR-003-CONS-06** Troca-se entrega mais demorada (até quase 15 horas de tentativas) e intervenção manual depois disso por não perder evento em indisponibilidades comuns e não acumular evento morto na fila ativa. O time aceitou que além dessa janela o problema é do cliente (`[09:17] Marcos`) e que o reprocessamento é decisão humana de um ADMIN (`[09:36] Sofia`).

## Referências

- Reunião (TRANSCRICAO.md): `[09:14] Larissa`, `[09:37] Marcos`, `[09:15] Diego`, `[09:16] Bruno`, `[09:16] Diego`, `[09:16] Larissa`, `[09:17] Diego`, `[09:17] Marcos`, `[09:17] Larissa`, `[09:18] Diego`, `[09:18] Bruno`, `[09:19] Larissa`, `[09:36] Sofia`, `[09:36] Larissa`, `[09:37] Larissa`, `[09:42] Diego`, `[09:48] Larissa`.
- [ADR-001: Outbox transacional no MySQL](ADR-001-outbox-transacional-no-mysql.md)
- [ADR-002: Worker em processo separado com polling](ADR-002-worker-em-processo-separado-com-polling.md)
- [ADR-005: Entrega at-least-once com X-Event-Id](ADR-005-entrega-at-least-once-com-x-event-id.md)
- [RFC](../RFC.md): seção Questões em aberto (contagem das tentativas).

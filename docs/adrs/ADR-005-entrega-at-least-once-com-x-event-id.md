# ADR-005: Entrega at-least-once com X-Event-Id

- Data do registro: 2026-12-07 (reunião: quinta-feira, data não informada na transcrição)
- Decisores: Diego (propôs em `[09:24] Diego`), Larissa (fechou em `[09:26] Larissa` e confirmou no resumo em `[09:48] Larissa`)
- Relacionados: [ADR-001](ADR-001-outbox-transacional-no-mysql.md) (relatesTo: o identificador nasce na inserção da outbox), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) (relatesTo: as retentativas são a principal fonte de duplicidade), [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) (relatesTo: headers enviados juntos), [ADR-007](ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) (relatesTo: linhas de outbox por evento)

## Status

Aceito.

## Contexto

- Os eventos são gravados na outbox e enviados por um worker separado (`[09:06] Diego`; ver ADR-001).
- Envio que falha é retentado com backoff exponencial, envio inicial + 5 retentativas (leitura adotada; ver RFC-QA-06 no [RFC](../RFC.md#questões-em-aberto)), em 1 min / 5 min / 30 min / 2 h / 12 h, e depois vai para a DLQ (`[09:17] Diego`, `[09:17] Larissa`; ver ADR-003).
- Cliente que não responde em 10 segundos é tratado como falha e marcado para retry (`[09:42] Diego`). Leitura derivada, não dita na reunião: o cliente pode ter processado o envio e só não ter respondido a tempo, e o retry chega como segunda entrega.
- Diego abriu o tema afirmando que "pode acontecer de o cliente receber o mesmo evento duas vezes" (`[09:24] Diego`).
- Bruno perguntou como o cliente diferencia um evento repetido de um novo (`[09:25] Bruno`).

## Direcionadores da decisão

- Garantir que o evento chegue ao cliente: "a gente vai garantir at-least-once" (`[09:24] Diego`). A atomicidade entre mudança de status e evento é tratada no [ADR-001](ADR-001-outbox-transacional-no-mysql.md).
- Evitar a coordenação dos dois lados que exactly-once exigiria (`[09:25] Diego`).
- Seguir o padrão de mercado que os clientes já conhecem: "Stripe faz assim, GitHub faz assim" (`[09:25] Diego`).
- Dar ao cliente um meio simples de identificar repetição (`[09:25] Bruno`).

## Decisão

- A garantia de entrega é at-least-once: o cliente pode receber o mesmo evento mais de uma vez e tem de estar preparado (`[09:24] Diego`).
- Cada evento leva o header `X-Event-Id` com um UUID gerado quando o evento entra na outbox (`[09:25] Diego`).
- O mesmo identificador também vai no payload, no campo event_id (`[09:43] Diego`).
- Por ser gerado na entrada da outbox, e não a cada envio, o identificador se repete nas retentativas do mesmo evento (consequência direta de `[09:25] Diego`).
- O cliente deduplica pelo `X-Event-Id` do lado dele (`[09:25] Diego`).
- A responsabilidade de deduplicar fica com o cliente; a mitigação é documentar isso em destaque no portal do desenvolvedor (`[09:25] Sofia`, `[09:26] Marcos`).
- Fechado como decisão em `[09:26] Larissa`: "At-least-once com X-Event-Id pra dedup do lado do cliente".
- "Único por evento" (`[09:25] Diego`) depende de quantas linhas de outbox nascem de uma mudança de status, o que decide se o mesmo `X-Event-Id` chega a endpoints diferentes; essa lacuna está registrada no [ADR-007](ADR-007-snapshot-do-payload-e-filtro-na-insercao.md).
- [LACUNA: não foi dito se o replay manual da DLQ, que "recoloca na outbox como pendente" (`[09:18] Diego`), preserva o `X-Event-Id` original ou gera um novo; sem preservar, o cliente não consegue deduplicar um replay. Vai para a seção Questões em aberto do [RFC](../RFC.md).]

## Alternativas Consideradas

### ADR-005-ALT-01: Exactly-once

- O que era: garantir que cada evento chegue ao cliente exatamente uma vez, sem duplicidade.
- Quem levantou: `[09:25] Diego`, ao descartá-la.
- Por que caiu: "Garantir exactly-once exigiria coordenação dos dois lados e fica muito mais complexo. At-least-once com event_id resolve 99% dos casos" (`[09:25] Diego`). É o padrão de mercado: "Stripe faz assim, GitHub faz assim" (`[09:25] Diego`).

## Consequências

### Positivas

- Junto com a outbox (ADR-001) e o retry (ADR-003), nenhum evento gravado é descartado por falha transitória do cliente (`[09:24] Diego`, `[09:41] Diego`).
- A plataforma não precisa de protocolo de confirmação nem de estado compartilhado com o cliente (consequência derivada de `[09:25] Diego`).
- O cliente tem uma chave estável e simples para deduplicar (`[09:25] Diego`).

### Negativas

- **ADR-005-CONS-01** Joga responsabilidade para o cliente (`[09:25] Sofia`): integração que não deduplica processa o mesmo evento duas vezes.
- **ADR-005-CONS-02** A mitigação depende de documentação no portal do desenvolvedor (`[09:26] Marcos`); é uma dependência fora do código, sem garantia de que todo cliente leia.
- **ADR-005-CONS-03** Como o `X-Timestamp` é o timestamp do envio (`[09:44] Diego`), duas entregas do mesmo evento não são idênticas byte a byte nos headers; o cliente precisa deduplicar pelo `X-Event-Id`, não pela requisição inteira (consequência derivada).
- **ADR-005-CONS-04** O comportamento no replay da DLQ e a semântica de "único por evento" ficam pendentes (lacuna na Decisão e no [ADR-007](ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)).

### Trade-off

- **ADR-005-CONS-05** Troca-se exactly-once, que exigiria coordenação dos dois lados, pelo modelo que Stripe e GitHub usam (`[09:25] Diego`). O custo de deduplicar vai para o cliente (`[09:25] Sofia`), mitigado pelo `X-Event-Id` estável e pela documentação em destaque no portal do desenvolvedor, que Marcos assumiu (`[09:26] Marcos`).

## Referências

- Transcrição da reunião: [TRANSCRICAO.md](../../TRANSCRICAO.md), falas `[09:24] Diego`, `[09:25] Bruno`, `[09:25] Diego`, `[09:25] Sofia`, `[09:26] Marcos`, `[09:26] Larissa`, `[09:06] Diego`, `[09:17] Diego`, `[09:17] Larissa`, `[09:18] Diego`, `[09:42] Diego`, `[09:43] Diego`, `[09:44] Diego`, `[09:48] Larissa`.
- [ADR-001](ADR-001-outbox-transacional-no-mysql.md): outbox transacional, onde o identificador do evento é gerado.
- [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md): retentativas e DLQ, origem das entregas repetidas.
- [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md): assinatura enviada junto com o `X-Event-Id`.
- [ADR-007](ADR-007-snapshot-do-payload-e-filtro-na-insercao.md): lacuna de uma linha de outbox por evento ou por webhook.
- [RFC](../RFC.md): seção Questões em aberto (replay e `X-Event-Id`).

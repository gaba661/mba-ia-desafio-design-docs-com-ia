# ADR-007: Snapshot do payload e filtro de eventos na inserção da outbox

- Data do registro: 2026-12-07 (reunião: quinta-feira, data não informada na transcrição)
- Decisores: Snapshot: Larissa, Diego e Bruno (fechamento em `[09:52] Bruno`, "Beleza, snapshot. Decidido"). Filtro: Bruno e Diego (`[09:34] Bruno`, `[09:34] Diego`), a partir da proposta de `[09:33] Marcos`
- Relacionados: [ADR-001](ADR-001-outbox-transacional-no-mysql.md) (dependsOn), [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md) (relatesTo), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) (relatesTo), [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md) (relatesTo)

## Status

Aceito. O filtro na inserção foi fechado em `[09:34] Diego` ("Concordo"). O snapshot foi fechado em `[09:52] Bruno`, depois que Marcos e Sofia saíram (logo após `[09:50] Larissa`), por isso não aparece no resumo de `[09:48] Larissa`.

## Contexto

- A outbox recebe o evento dentro da mesma transação da mudança de status ([ADR-001](ADR-001-outbox-transacional-no-mysql.md), `[09:06] Diego`, `[09:40] Bruno`). A inserção é feita por uma função que recebe o client da transação, o pedido e os status de origem e destino ([ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md), `[09:41] Bruno`).
- O worker lê a outbox em polling e faz o envio HTTP ([ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), `[09:09] Diego`).
- Cada webhook escolhe os status que quer ouvir, por exemplo "só quero saber quando vira SHIPPED e DELIVERED" (`[09:33] Marcos`). Os status possíveis são os do enum `OrderStatus` em `prisma/schema.prisma`.
- O payload é enxuto e não leva os itens do pedido; quem quiser detalhes consulta o pedido depois (`[09:43] Diego`, `[09:44] Bruno`).
- O filtro foi fechado no meio da reunião: Diego perguntou onde aplicar (`[09:34] Diego`), Bruno propôs a inserção e Diego disse "Concordo" (`[09:34] Bruno`, `[09:34] Diego`).
- Só o snapshot ficou para o fim: Bruno perguntou depois do resumo final se a outbox guarda o payload pronto ou só a referência ao pedido (`[09:51] Bruno`), e o tema fechou em `[09:52] Bruno`.

## Direcionadores da decisão

- O evento deve refletir o estado do pedido no momento da mudança: "Se o pedido mudar depois, o evento ainda reflete o estado de quando o status mudou. Senão tem caso esquisito" (`[09:52] Larissa`).
- Não acumular linhas que ninguém vai consumir: "Economiza linha na tabela" (`[09:34] Bruno`).
- Preocupação com o volume da outbox e o desempenho do worker (`[09:07] Bruno`); índice e lote no [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md).

## Decisão

- **Snapshot:** a linha da outbox guarda o payload já renderizado no momento da inserção, e não só a referência ao pedido (`[09:52] Larissa`, `[09:52] Diego`, `[09:52] Bruno`). O envio usa esse conteúdo como está.
- **Filtro na inserção:** ao gravar o evento, compara-se o novo status com os filtros dos webhooks do customer. Se nenhum webhook do customer quer aquele status, o evento nem é inserido (`[09:33] Marcos`, `[09:34] Bruno`, `[09:34] Diego`).
- Os dois acontecem no mesmo ponto: dentro da transação da mudança de status, antes do commit ([ADR-001](ADR-001-outbox-transacional-no-mysql.md)).
- [LACUNA: se a outbox terá uma linha por evento ou uma por webhook interessado. Com uma linha por evento e dois webhooks do mesmo customer com filtros diferentes, a reunião não diz como o worker escolhe os destinatários sem consultar o filtro de novo no envio; a escolha também decide se o mesmo `X-Event-Id` chega a endpoints diferentes ([ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)). Vai para a seção Questões em aberto do [RFC](../RFC.md).]
- [LACUNA: o que acontece com um evento já inserido cujo webhook é desativado ou removido antes do envio.]

## Alternativas Consideradas

1. ADR-007-ALT-01: **Guardar só o `order_id` e renderizar o payload na hora do envio.** Levantada como pergunta por `[09:51] Bruno`. Descartada por `[09:52] Larissa`: se o pedido mudar entre a inserção e o envio, o evento deixaria de refletir o estado da hora da mudança ("caso esquisito"). Diego e Bruno concordaram (`[09:52] Diego`, `[09:52] Bruno`).
2. ADR-007-ALT-02: **Filtrar só na hora do envio.** Levantada como pergunta por `[09:34] Diego`. Descartada por `[09:34] Bruno`: filtrando na inserção, "se nenhum webhook do customer quer aquele status, nem insere. Economiza linha na tabela". Não houve outro argumento na reunião; Diego concordou em seguida (`[09:34] Diego`).

## Consequências

### Positivas

- O cliente recebe o estado do pedido no momento da mudança, mesmo que o envio aconteça horas depois por causa do retry (`[09:52] Larissa`; janela de retry de quase 15 h em `[09:17] Diego`).
- Todas as tentativas de um evento levam o mesmo conteúdo (consequência derivada do snapshot).
- O worker não precisa ler o pedido para montar o envio; usa só a outbox (consequência derivada de `[09:52] Larissa` e [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)).
- A outbox não recebe eventos sem interessado, o que reduz linhas e trabalho do worker (`[09:34] Bruno`).

### Negativas

- **ADR-007-CONS-01** Mudança de filtro não afeta eventos já inseridos: um webhook que passa a ouvir um status não recebe mudanças anteriores, e um status removido do filtro ainda pode ser entregue se o evento já estava na outbox (consequência derivada, não discutida na reunião).
- **ADR-007-CONS-02** Webhook cadastrado depois da mudança de status não recebe aquele evento (consequência derivada do filtro na inserção).
- **ADR-007-CONS-03** A transação de mudança de status, já descrita como pesada (`[09:04] Bruno`), passa a ler a configuração de webhooks do customer e a montar o payload. Erro nessas etapas derruba a mudança de status, pela regra de rollback de `[09:40] Bruno` (consequência derivada).
- **ADR-007-CONS-04** Cada linha guarda o payload completo, não só uma referência, e o crescimento da tabela pesa mais (consequência derivada; arquivamento no [ADR-001](ADR-001-outbox-transacional-no-mysql.md)).
- **ADR-007-CONS-05** Mudança no formato do payload não vale para eventos pendentes já gravados (consequência derivada do snapshot).

### Trade-off

- **ADR-007-CONS-06** Troca-se flexibilidade no envio (filtro e conteúdo sempre atuais) por fidelidade ao momento da mudança e por uma outbox menor. O custo é mais trabalho dentro da transação crítica e eventos congelados na forma em que entraram (`[09:34] Bruno`, `[09:52] Larissa`).

## Referências

- Falas: `[09:04] Bruno`, `[09:06] Diego`, `[09:07] Bruno`, `[09:08] Diego`, `[09:09] Diego`, `[09:17] Diego`, `[09:33] Marcos`, `[09:34] Diego`, `[09:34] Bruno`, `[09:40] Bruno`, `[09:41] Bruno`, `[09:43] Diego`, `[09:44] Bruno`, `[09:48] Larissa`, `[09:51] Bruno`, `[09:52] Larissa`, `[09:52] Diego`, `[09:52] Bruno`.
- Código: ADR-007-COD-01 `prisma/schema.prisma` (enum `OrderStatus`, base do filtro de status).
- ADRs: [ADR-001](ADR-001-outbox-transacional-no-mysql.md), [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md).
- [RFC](../RFC.md): seção Questões em aberto (linhas de outbox por evento ou por webhook).

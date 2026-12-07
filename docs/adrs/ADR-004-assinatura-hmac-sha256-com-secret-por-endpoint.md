# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint

- Data do registro: 2026-12-07 (reunião: quinta-feira, data não informada na transcrição)
- Decisores: Sofia (fechou em `[09:22] Sofia`), Larissa (confirmou no resumo em `[09:48] Larissa`)
- Relacionados: [ADR-001](ADR-001-outbox-transacional-no-mysql.md) (relatesTo: origem dos eventos assinados), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) (relatesTo: retentativas reenviam o corpo assinado), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) (relatesTo: headers de assinatura e de identificação saem juntos)

## Status

Aceito.

## Contexto

- A plataforma passa a enviar eventos com dados de pedidos para um endpoint fora da própria infraestrutura (`[09:19] Sofia`).
- O cliente precisa validar que a requisição veio da plataforma e que ninguém adulterou o payload no caminho (`[09:19] Sofia`).
- A configuração de webhook guarda url, secret, customer_id e estado ativo (`[09:21] Bruno`, confirmado por `[09:21] Sofia`).
- Um cliente pode ter vários endpoints: o `X-Webhook-Id` foi pedido "pra cliente que tem vários conseguir saber qual cadastro caiu naquele envio" (`[09:44] Sofia`).
- Já houve cliente que vazou secret em log da própria aplicação (`[09:22] Diego`).
- A exigência de URL https foi tratada na reunião como validação de schema, "nem é decisão arquitetural" (`[09:23] Sofia`). Fica fora deste ADR.

## Direcionadores da decisão

- Autenticidade e integridade verificáveis pelo cliente, sem canal extra (`[09:19] Sofia`).
- Padrão que o cliente consiga implementar com biblioteca pronta: "todo cliente sério tem biblioteca pra isso" (`[09:20] Sofia`).
- Limitar o raio de um vazamento: "se vaza uma, vaza tudo" (`[09:21] Sofia`).
- Recuperar de um vazamento sem derrubar a integração do cliente (`[09:21] Sofia`, `[09:22] Diego`).

## Decisão

- Cada envio é assinado com HMAC-SHA256 calculado sobre o corpo do request (`[09:20] Sofia`, `[09:22] Sofia`).
- A assinatura vai no header `X-Signature` (`[09:20] Sofia`, `[09:44] Diego`).
- Cada endpoint de webhook tem uma secret única; não existe secret global da plataforma (`[09:21] Sofia`).
- A secret é gerada pela plataforma e devolvida ao cliente na criação do webhook (`[09:31] Marcos`).
- A secret é rotacionável pela API, a pedido do cliente (`[09:21] Sofia`).
- Na rotação, a secret antiga continua válida por 24 h em paralelo com a nova; depois disso, a antiga deixa de valer (`[09:21] Sofia`).
- `X-Timestamp` e assinatura: a decisão fala em HMAC "sobre o corpo do request" (`[09:22] Sofia`), e o `X-Timestamp` foi citado só "pra cliente conseguir detectar replay attack se quiser" (`[09:44] Diego`). Leitura derivada: o header fica fora do cálculo. [LACUNA: ninguém disse se o `X-Timestamp` entra na assinatura; vai para a seção Questões em aberto do [RFC](../RFC.md).]
- Qual secret assina os envios durante as 24 h de convivência (a nova, a antiga ou as duas): [LACUNA: não foi definido na reunião; afeta como o cliente verifica durante a migração. Vai para a seção Questões em aberto do [RFC](../RFC.md).]
- Formato da assinatura no header: não foi dito na reunião; detalhe no [FDD](../FDD.md).

## Alternativas Consideradas

### ADR-004-ALT-01: Secret global da plataforma

- O que era: uma única secret compartilhada por todos os endpoints de todos os clientes.
- Quem levantou: `[09:21] Sofia`, ao descartá-la.
- Por que caiu: "Senão se vaza uma, vaza tudo" (`[09:21] Sofia`). Um vazamento em qualquer cliente comprometeria a verificação de todos os outros.

### ADR-004-ALT-02: Rotação sem período de convivência

- O que era: ao rotacionar, a secret antiga deixaria de valer no mesmo instante.
- Quem levantou: alternativa derivada, não dita como opção na reunião; o descarte está implícito em `[09:21] Sofia`.
- Por que caiu: o cliente precisa de "tempo de migrar os sistemas dele" (`[09:21] Sofia`). Sem convivência, os envios assinados com a secret nova seriam rejeitados até o cliente terminar a troca, o que interromperia a integração.

## Consequências

### Positivas

- O cliente consegue verificar origem e integridade de cada envio com biblioteca padrão de HMAC-SHA256 (`[09:19] Sofia`, `[09:20] Sofia`).
- Vazamento de uma secret compromete só o endpoint dela, não os demais clientes (`[09:21] Sofia`).
- Um cliente que vazar a secret, como já aconteceu (`[09:22] Diego`), consegue trocá-la sem parar de receber eventos, graças às 24 h de convivência (`[09:21] Sofia`).

### Negativas

- **ADR-004-CONS-01** Se o `X-Timestamp` ficar fora da assinatura (leitura derivada, ver Decisão), ele não serve sozinho contra replay de uma requisição capturada, embora citado para isso "se quiser" (`[09:44] Diego`). Vai para a seção Riscos e mitigação do [FDD](../FDD.md).
- **ADR-004-CONS-02** Como o HMAC exige o valor da secret no momento de assinar, a plataforma precisa guardá-la de forma recuperável, não só um hash (consequência derivada). [LACUNA: como a secret é armazenada no banco não foi discutido; item para a revisão de segurança.]
- **ADR-004-CONS-03** Durante as 24 h de rotação existem duas secrets válidas por endpoint, o que aumenta o estado a controlar e a superfície de exposição nesse intervalo (consequência derivada de `[09:21] Sofia`).
- **ADR-004-CONS-04** A verificação é responsabilidade do cliente: quem não validar a assinatura do seu lado não tem a proteção (`[09:20] Sofia`, "Cliente verifica do lado dele").
- **ADR-004-CONS-05** O deploy depende de pelo menos 2 dias úteis de revisão de segurança da Sofia sobre HMAC e geração de secret (`[09:46] Sofia`), já incluídos nas 3 sprints (`[09:47] Larissa`).

### Trade-off

- **ADR-004-CONS-06** Troca-se simplicidade (uma secret só, troca instantânea) por isolamento de vazamento e rotação sem interrupção. O motivo é um caso real: um cliente já vazou a secret em log da própria aplicação (`[09:22] Diego`), e com secret por endpoint e 24 h de convivência esse cliente troca a dele sem afetar os outros nem parar de receber. O custo fica em gestão de secret por endpoint, convivência de duas secrets por 24 h e armazenamento recuperável que precisa passar pela revisão de segurança.

## Referências

- Transcrição da reunião: [TRANSCRICAO.md](../../TRANSCRICAO.md), falas `[09:19] Sofia`, `[09:20] Sofia`, `[09:21] Sofia`, `[09:22] Sofia`, `[09:23] Sofia`, `[09:21] Bruno`, `[09:22] Diego`, `[09:31] Marcos`, `[09:44] Diego`, `[09:44] Sofia`, `[09:46] Sofia`, `[09:47] Larissa`, `[09:48] Larissa`.
- [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md): identificação do evento por `X-Event-Id`, enviado junto com a assinatura.
- [ADR-001](ADR-001-outbox-transacional-no-mysql.md): origem dos eventos assinados (outbox).
- [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md): retentativas reenviam o mesmo corpo assinado.
- [RFC](../RFC.md) (Questões em aberto) e [FDD](../FDD.md) (Riscos e mitigação, formato da assinatura).

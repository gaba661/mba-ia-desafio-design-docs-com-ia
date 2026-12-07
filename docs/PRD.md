# PRD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| Versão | 1.0 |
| Data do registro | 2026-12-07 |
| Responsável | Gabriel Carlota |
| Status | Em revisão |
| Origem | Reunião técnica de quinta-feira, [TRANSCRICAO.md](../TRANSCRICAO.md) |
| Documentos relacionados | [RFC](RFC.md), [FDD](FDD.md), [índice dos ADRs](adrs/README.md) |

Convenção: toda afirmação traz a fala de origem no formato `[hh:mm] Nome`. O que a reunião não respondeu aparece como `[LACUNA: ...]` ou como **hipótese do autor**, nunca como fato.

## Resumo e contexto da feature

- PRD-CTX-01: A plataforma passa a avisar os clientes B2B, por uma chamada à URL que eles cadastrarem, sempre que o status de um pedido deles mudar (`[09:00] Marcos`).
- PRD-CTX-02: O aviso chega no que os clientes chamam de "tempo real"; a meta está em [PRD-NFR-01](#requisitos-não-funcionais) (`[09:02] Marcos`).
- PRD-CTX-03: A comunicação é só de saída: a plataforma envia, o cliente recebe (`[09:02] Marcos`).
- PRD-CTX-04: Cada aviso é assinado, para o cliente confirmar que veio da plataforma e não foi adulterado (`[09:19] Sofia`).
- PRD-CTX-05: Nesta fase a gestão é feita só pela API; não há tela (`[09:40] Larissa`).

## Problema e motivação

- PRD-CTX-06: Atlas Comercial, MaxDistribuição e Nova Cargo fizeram um pedido formal para serem notificados quando o status dos pedidos muda (`[09:00] Marcos`).
- PRD-CTX-07: Hoje eles consultam a listagem de pedidos de tempos em tempos para descobrir mudanças; a integração fica "lenta e cara pra eles" (`[09:00] Marcos`).
- PRD-CTX-08: O que importa para eles é não ficar "pendurado" atualizando manualmente (`[09:02] Marcos`).
- PRD-CTX-09: Risco comercial: a Atlas sinalizou que pode migrar para um concorrente se a entrega não sair até o fim do trimestre (`[09:00] Marcos`); depois, Marcos informou que a Atlas quer a entrega para o fim de novembro (`[09:45] Marcos`).
- **Hipótese do autor:** com o aviso ativo, os clientes deixam de depender da consulta periódica. A reunião não mediu o volume atual dessas consultas.

## Público-alvo e cenários de uso

| Público | Papel na feature | Origem |
|---|---|---|
| PRD-CEN-01: Equipes de integração dos clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) | Recebem os avisos, validam a assinatura e descartam duplicatas | `[09:00] Marcos`, `[09:25] Diego` |
| PRD-CEN-02: Usuários da plataforma que representam o cliente | Cadastram e mantêm os webhooks pela API, autenticados | `[09:32] Marcos` |
| PRD-CEN-03: Administradores da plataforma | Reprocessam avisos que esgotaram as tentativas (permissão em PRD-NFR-11) | `[09:36] Sofia` |

Cenários:

1. PRD-CEN-04: **Cadastro com filtro.** O cliente cadastra uma URL e diz que só quer saber quando o pedido vira SHIPPED ou DELIVERED; recebe a secret na resposta (`[09:31] Marcos`, `[09:33] Marcos`).
2. PRD-CEN-05: **Aviso em tempo real.** Um pedido muda de status; o cliente recebe o aviso dentro da meta de PRD-NFR-01, valida a assinatura e usa o identificador do evento para não processar duas vezes (`[09:02] Marcos`, `[09:25] Diego`).
3. PRD-CEN-06: **Manutenção planejada.** O sistema do cliente fica fora por duas horas; as retentativas automáticas entregam o aviso quando ele volta (`[09:16] Diego`).
4. PRD-CEN-07: **Secret vazada.** O cliente vaza a secret em log, como já aconteceu (`[09:22] Diego`); pede uma nova e tem 24 horas para trocar nos sistemas dele sem perder avisos (`[09:21] Sofia`).
5. PRD-CEN-08: **Queda longa.** O cliente fica fora por mais de quase 15 horas; o aviso sai das retentativas e um administrador pode reprocessá-lo depois, com registro de quem fez (`[09:17] Marcos`, `[09:36] Sofia`).
6. PRD-CEN-09: **Investigação.** O cliente consulta os envios mais recentes para ver o que falhou e quanto o sistema dele demorou a responder (`[09:34] Marcos`).
7. PRD-CEN-10: **Vários cadastros.** Um cliente com mais de um webhook identifica qual cadastro gerou cada aviso (`[09:44] Sofia`).

## Objetivos e métricas de sucesso

| Objetivo | Métrica | Meta | Origem |
|---|---|---|---|
| PRD-OBJ-01: Avisar a mudança de status em "tempo real" | Latência da notificação, medida como definido em PRD-NFR-01 | Abaixo de 10 segundos | `[09:02] Marcos` |
| PRD-OBJ-02: Atender os clientes que fizeram o pedido | Clientes solicitantes recebendo avisos em produção | 3 (Atlas Comercial, MaxDistribuição, Nova Cargo) | `[09:00] Marcos` (meta derivada do pedido formal) |
| PRD-OBJ-03: Entregar no prazo pedido pela Atlas | Data de disponibilização da feature | Fim de novembro, relativo à reunião: a transcrição não traz data nem ano da reunião (só "quinta-feira"), e a data do registro deste documento não é a data da reunião. Estimativa do time: 3 sprints com a revisão de segurança incluída | `[09:45] Marcos`, `[09:47] Larissa` |
| PRD-OBJ-04: Não perder aviso em indisponibilidades comuns do cliente | Janela coberta pelas retentativas automáticas | Quase 15 horas: envio inicial + 5 retentativas (1 min, 5 min, 30 min, 2 h, 12 h; leitura adotada, ver [RFC-QA-06](RFC.md#questões-em-aberto)) | `[09:17] Diego`, `[09:17] Larissa` |
| PRD-OBJ-05: Reduzir a consulta periódica dos clientes | Volume de consultas à listagem de pedidos feitas pelos 3 clientes | [LACUNA: a reunião não fixou número nem linha de base] | `[09:00] Marcos` |
| PRD-OBJ-06: Medir falhas antes de decidir o aviso por e-mail | Falhas repetidas de entrega por cliente | [LACUNA: sem meta; a reunião só disse "depois que a gente medir o impacto"] | `[09:37] Larissa` |

## Escopo

### Incluso

- Cadastro, edição, remoção e listagem de webhooks por customer, pela API (`[09:31] Marcos`, `[09:33] Bruno`).
- Escolha, por webhook, dos status de pedido que geram aviso (`[09:33] Marcos`).
- Aviso assinado a cada mudança de status de pedido (`[09:20] Sofia`, `[09:40] Bruno`).
- Rotação de secret com 24 horas de convivência (`[09:21] Sofia`).
- Retentativas automáticas e guarda dos avisos que esgotaram as tentativas (`[09:15] Diego`, `[09:18] Diego`).
- Reprocessamento manual por administrador, com auditoria (`[09:36] Sofia`).
- Histórico dos envios mais recentes por webhook (`[09:34] Marcos`).
- Documentação de integração e de deduplicação no portal do desenvolvedor (`[09:26] Marcos`, `[09:40] Marcos`).

### Fora de escopo

| Item | Situação | Origem |
|---|---|---|
| PRD-ESC-01: Aviso por e-mail quando o webhook falha repetidamente | Adiado para a próxima fase, depois de medir o impacto ([RFC-QA-02](RFC.md#questões-em-aberto)) | `[09:37] Larissa` |
| PRD-ESC-02: Painel visual para o cliente ver os webhooks | Descartado nesta fase: "Painel é projeto separado do time de frontend" | `[09:40] Larissa` |
| PRD-ESC-03: Limite de taxa de envio por cliente (rate limiting) | Adiado: "observar e decidir depois" ([RFC-QA-01](RFC.md#questões-em-aberto)) | `[09:39] Larissa` |
| PRD-ESC-04: Garantia de ordem global entre pedidos | Descartado; os clientes "nunca pediram" | `[09:14] Marcos` |
| PRD-ESC-05: Vários workers em paralelo | Adiado: "problema do futuro, não agora" ([RFC-QA-03](RFC.md#questões-em-aberto)) | `[09:13] Diego` |
| PRD-ESC-06: Arquivamento dos avisos entregues depois de cerca de 30 dias | "fora do escopo dessa feature" | `[09:08] Diego` |
| PRD-ESC-07: Webhooks de entrada (cliente enviando para a plataforma) | Fora: "Só saindo da gente pra eles" | `[09:02] Marcos` |
| PRD-ESC-08: Entrega exatamente uma vez (exactly-once) | Descartado por exigir coordenação dos dois lados ([RFC-ALT-04](RFC.md#alternativas-consideradas)) | `[09:25] Diego` |

## Requisitos funcionais

Prioridade: avaliação do autor. A reunião não priorizou requisitos entre si; todos entram nesta fase.

| ID | Requisito | Prioridade | Origem |
|---|---|---|---|
| PRD-FR-01 | O cliente cadastra um webhook informando a URL e a lista de status que quer receber; a plataforma gera a secret e a devolve na criação | Alta | `[09:31] Marcos` |
| PRD-FR-02 | O cliente edita um webhook cadastrado | Alta | `[09:33] Bruno` |
| PRD-FR-03 | O cliente remove um webhook cadastrado | Alta | `[09:33] Bruno` |
| PRD-FR-04 | O cliente lista os webhooks de um customer | Alta | `[09:33] Bruno` |
| PRD-FR-05 | Cada webhook recebe só os status escolhidos. O momento em que o filtro é aplicado está no [ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) | Alta | `[09:33] Marcos` |
| PRD-FR-06 | A cada mudança de status de pedido, a plataforma envia um aviso assinado aos webhooks interessados | Alta | `[09:40] Bruno` |
| PRD-FR-07 | O aviso traz os dados básicos do pedido e da mudança (de qual status para qual), sem a lista de itens; o cliente consulta o pedido se quiser detalhes | Média | `[09:43] Diego` |
| PRD-FR-08 | O cliente pede uma nova secret pela API; a anterior continua válida por 24 horas e depois deixa de valer | Alta | `[09:21] Sofia` |
| PRD-FR-09 | O cliente consulta o histórico dos envios mais recentes de um webhook (limite em PRD-NFR-13), com sucesso ou falha, conteúdo enviado, resposta recebida e tempo de resposta | Média | `[09:34] Marcos` |
| PRD-FR-10 | Quando o cliente não recebe, a plataforma tenta de novo automaticamente e, esgotadas as tentativas, guarda o aviso para reprocessamento | Alta | `[09:15] Diego` |
| PRD-FR-11 | Um administrador reprocessa manualmente um aviso guardado, que volta para a fila de envio; quem pode reprocessar está em PRD-NFR-11 | Alta | `[09:18] Diego`, `[09:36] Larissa` |
| PRD-FR-12 | Todo reprocessamento registra quem o fez, para auditoria | Alta | `[09:36] Sofia` |
| PRD-FR-13 | Cada evento leva um identificador único, igual em todas as entregas do mesmo evento, para o cliente descartar duplicatas | Alta | `[09:25] Diego` |
| PRD-FR-14 | Cada aviso identifica o cadastro de webhook que o originou, para clientes com mais de um cadastro | Média | `[09:44] Sofia` |
| PRD-FR-15 | Cadastro, edição, remoção e listagem ficam disponíveis a "qualquer role autenticada", "por enquanto". Rotação de secret e histórico de entregas também ficam abertos a qualquer role autenticada (proposta do FDD, ver [FDD](FDD.md#contratos-públicos)) | Alta | `[09:36] Marcos`, `[09:37] Sofia` |

Contratos, rotas e formatos: [FDD](FDD.md#contratos-públicos).

## Requisitos não funcionais

| ID | Categoria | Requisito | Origem |
|---|---|---|---|
| PRD-NFR-01 | Desempenho | Aviso em menos de 10 segundos, medido do momento em que a mudança de status é confirmada até o primeiro envio da notificação ao cliente; o ciclo de leitura a cada 2 segundos acrescenta até ~2 s, dentro da meta | `[09:02] Marcos`, `[09:10] Larissa` |
| PRD-NFR-02 | Desempenho | A mudança de status não espera o cliente responder; cliente lento não atrasa outros pedidos | `[09:04] Bruno` |
| PRD-NFR-03 | Desempenho | Cliente que não responde em 10 segundos é tratado como falha e entra em retentativa | `[09:42] Diego` |
| PRD-NFR-04 | Confiabilidade | Não existe mudança de status sem aviso registrado: se o registro do aviso falhar, a mudança de status também não acontece | `[09:40] Bruno` |
| PRD-NFR-05 | Confiabilidade | Envio inicial + 5 retentativas (1 min, 5 min, 30 min, 2 h, 12 h; leitura adotada, ver [RFC-QA-06](RFC.md#questões-em-aberto)), cobrindo quase 15 horas; depois o aviso vai para a fila de falhas permanentes | `[09:17] Larissa` |
| PRD-NFR-06 | Confiabilidade | Entrega pelo menos uma vez: o cliente pode receber o mesmo aviso mais de uma vez e deve estar preparado | `[09:24] Diego` |
| PRD-NFR-07 | Confiabilidade | Ordem garantida só dentro do mesmo pedido e enquanto houver um único worker; não há ordem global | `[09:13] Larissa` |
| PRD-NFR-08 | Confiabilidade | O aviso reflete o pedido no momento da mudança, mesmo que o pedido mude depois | `[09:52] Larissa` |
| PRD-NFR-09 | Segurança | Assinatura HMAC-SHA256 sobre o corpo, com secret única por webhook, nunca global | `[09:22] Sofia` |
| PRD-NFR-10 | Segurança | Só URLs https; cadastro com http é recusado com erro de validação | `[09:23] Sofia` |
| PRD-NFR-11 | Segurança | Reprocessar a fila de falhas é exclusivo de ADMIN: "não é coisa de operador" | `[09:36] Sofia` |
| PRD-NFR-12 | Limites | Aviso acima de 64 KB não é enviado e gera erro; não é truncado | `[09:23] Sofia`, `[09:24] Larissa` |
| PRD-NFR-13 | Limites | O histórico mostra no máximo os 100 envios mais recentes por webhook | `[09:34] Marcos` |
| PRD-NFR-14 | Compatibilidade | Sem infraestrutura nova: o time é pequeno e a feature não pode exigir serviço novo para ele manter (como, ver [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md) e [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)) | `[09:07] Diego` |
| PRD-NFR-15 | Compatibilidade | Segue os padrões atuais do projeto; detalhe no [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) | `[09:30] Larissa` |

## Decisões e trade-offs principais

| Decisão | Trade-off em uma frase | ADR |
|---|---|---|
| PRD-DEC-01: Aviso registrado numa outbox no MySQL, na mesma transação da mudança de status | Consistência garantida entre status e aviso, ao custo de uma falha no registro bloquear a mudança de status | [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md) |
| PRD-DEC-02: Worker único, em processo separado, lendo a cada 2 segundos | Simplicidade e ordem por pedido, ao custo de até ~2 s de atraso e de não escalar horizontalmente nesta fase | [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| PRD-DEC-03: Envio inicial + 5 retentativas (1 min, 5 min, 30 min, 2 h, 12 h; leitura adotada, ver [RFC-QA-06](RFC.md#questões-em-aberto)), com backoff e fila de falhas guardada à parte | Cobre quase 15 horas sem perder aviso, ao custo de reprocessamento manual depois disso | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| PRD-DEC-04: HMAC-SHA256 com secret por webhook e rotação de 24 horas | Vazamento isolado em um cliente, ao custo de gerir uma secret por webhook | [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) |
| PRD-DEC-05: Entrega pelo menos uma vez, com identificador único por evento | Muito mais simples que exactly-once, ao custo de o cliente deduplicar | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| PRD-DEC-06: Reuso dos padrões existentes do projeto | Consistência e velocidade para um time pequeno, ao custo de menos liberdade no desenho do módulo | [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |
| PRD-DEC-07: Conteúdo do aviso congelado e filtro aplicado no registro | Aviso fiel ao momento da mudança e menos registros, ao custo de mudanças de filtro valerem só para eventos futuros (consequência derivada, não discutida na reunião) | [ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) |

## Dependências

| Dependência | Por que importa | Origem |
|---|---|---|
| PRD-DEP-01: Revisão de segurança da Sofia, de pelo menos 2 dias úteis antes do deploy, com foco em HMAC e geração de secret | Sem ela, não sobe | `[09:46] Sofia`, `[09:49] Sofia` |
| PRD-DEP-02: Documentação no portal do desenvolvedor (integração, assinatura, deduplicação), sob responsabilidade do Marcos | O cliente precisa saber validar e deduplicar | `[09:26] Marcos`, `[09:40] Marcos` |
| PRD-DEP-03: Clientes implementarem a validação da assinatura e o descarte de duplicatas do lado deles | Sem isso, a proteção e a entrega pelo menos uma vez não funcionam para o cliente | `[09:20] Sofia`, `[09:25] Sofia` |
| PRD-DEP-04: Usuários da plataforma que representam cada cliente, autenticados no sistema atual | São eles que cadastram os webhooks | `[09:32] Marcos` |
| PRD-DEP-05: Confirmação do prazo com a Atlas e atualização dos clientes | Alinha a expectativa de entrega | `[09:47] Marcos`, `[09:49] Marcos` |
| PRD-DEP-06: Sessão de revisão do design com Bruno e Diego antes de codar | Valida o design da feature antes da implementação | `[09:50] Larissa` |
| PRD-DEP-07: Um processo a mais (o worker) em cada ambiente, no mesmo banco | Sem ele, nenhum aviso sai | `[09:11] Diego` |
| PRD-DEP-08: Decisões pendentes que afetam o cliente: permissões do cadastro ([RFC-QA-04](RFC.md#questões-em-aberto)), customer no corpo ou no caminho ([RFC-QA-05](RFC.md#questões-em-aberto)), contagem das tentativas ([RFC-QA-06](RFC.md#questões-em-aberto)), assinatura durante a rotação ([RFC-QA-07](RFC.md#questões-em-aberto)), aviso na criação do pedido ([RFC-QA-11](RFC.md#questões-em-aberto)) | Mudam o que o portal documenta | [RFC](RFC.md#questões-em-aberto) |

Cronograma estimado (`[09:46] Larissa`): outbox e fila de falhas, 1 sprint; worker e retentativas, 1 sprint; cadastro e histórico, meia sprint; integração com pedidos e testes ponta a ponta, meia sprint; assinatura e validações, "mais um pouco". Total de 3 sprints com a revisão de segurança no fim (`[09:47] Larissa`). [LACUNA: duração da sprint e datas absolutas não constam da transcrição.]

## Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação | Origem |
|---|---|---|---|---|---|
| PRD-RISK-01 | Atraso em relação ao prazo da Atlas e perda do cliente para um concorrente | Média | Alto | Estimativa de 3 sprints já com a revisão de segurança; Marcos confirma o prazo com a Atlas (`[09:47] Marcos`) | `[09:00] Marcos`, `[09:45] Marcos` |
| PRD-RISK-02 | Cliente que não deduplica processa o mesmo aviso duas vezes | Média | Médio | Identificador único por evento e destaque no portal do desenvolvedor (`[09:26] Marcos`) | `[09:25] Sofia` |
| PRD-RISK-03 | Vazamento da secret de um cliente | Média | Alto | Secret única por webhook e rotação com 24 horas de convivência (`[09:21] Sofia`) | `[09:22] Diego` |
| PRD-RISK-04 | Cadastro aberto demais. O que a reunião aceitou: CRUD aberto a "qualquer role autenticada", "por enquanto" (pergunta de `[09:36] Marcos`, resposta de `[09:37] Sofia`). Achado do código, risco não discutido na reunião: o sistema atual não liga usuário a customer (ver [RFC](RFC.md#impacto-e-riscos)), então qualquer usuário autenticado configuraria webhook de qualquer customer | Média | Alto | Endurecer as permissões depois, como a Sofia previu ([RFC-QA-04](RFC.md#questões-em-aberto)), e levar o achado à revisão de segurança (`[09:46] Sofia`) | `[09:36] Marcos`, `[09:37] Sofia`; achado do código |
| PRD-RISK-05 | Cliente fora do ar por mais de quase 15 horas deixa de receber automaticamente | Baixa | Médio | Reprocessamento manual por administrador, PRD-FR-11 (`[09:18] Diego`) e histórico de envios para o cliente investigar (`[09:34] Marcos`); aviso por e-mail fica para a próxima fase (`[09:37] Larissa`) | `[09:17] Marcos` |
| PRD-RISK-06 | Rajada de avisos para um cliente com muitos pedidos mudando ao mesmo tempo, sem limite de taxa | Média | Médio | Observar e decidir depois ([RFC-QA-01](RFC.md#questões-em-aberto), `[09:39] Larissa`) | `[09:38] Diego` |
| PRD-RISK-07 | Falha no registro do aviso bloqueia a mudança de status, operação central de pedidos. O bloqueio em si é o comportamento desejado: "Não pode ter caso de status mudar e evento não sair" (`[09:40] Bruno`); o risco é ele acontecer com frequência | Baixa | Alto | Testes ponta a ponta da integração com a mudança de status (`[09:46] Larissa`) e acompanhamento das falhas de mudança de status depois do deploy (**hipótese do autor**: a reunião não discutiu esse acompanhamento) | `[09:40] Bruno` |

Nota: probabilidade e impacto são avaliação do autor; a reunião não os quantificou. O risco e a mitigação têm origem na reunião ou no código, indicada em cada linha.

## Critérios de aceitação

| ID | Critério verificável | Origem |
|---|---|---|
| PRD-CA-01 | Em ambiente de teste, uma mudança para um status escolhido atende PRD-NFR-01 | `[09:02] Marcos` |
| PRD-CA-02 | Uma mudança para um status fora da lista do webhook não gera aviso | `[09:33] Marcos` |
| PRD-CA-03 | Cadastro com URL http é recusado; com https é aceito e a resposta traz a secret gerada pela plataforma | `[09:23] Sofia`, `[09:31] Marcos` |
| PRD-CA-04 | O cliente valida a assinatura HMAC-SHA256 do aviso com a secret do cadastro; um corpo alterado não valida | `[09:20] Sofia` |
| PRD-CA-05 | Depois de pedir nova secret, o cliente que ainda usa a antiga continua validando os avisos por 24 horas e deixa de validar depois | `[09:21] Sofia` |
| PRD-CA-06 | Com o endpoint do cliente fora do ar, a entrega segue o envio inicial + 5 retentativas (1 min, 5 min, 30 min, 2 h, 12 h; leitura adotada, ver [RFC-QA-06](RFC.md#questões-em-aberto)) e, esgotadas as tentativas, o aviso vai para a fila de falhas | `[09:17] Larissa` |
| PRD-CA-07 | Um reprocessamento feito por quem atende PRD-NFR-11 devolve o aviso à fila (PRD-FR-11) e fica registrado com o usuário (PRD-FR-12); quem não atende PRD-NFR-11 é recusado | `[09:36] Sofia` |
| PRD-CA-08 | Duas entregas do mesmo evento trazem o mesmo identificador | `[09:25] Diego` |
| PRD-CA-09 | Se o registro do aviso falhar, a mudança de status não é aplicada | `[09:40] Bruno` |
| PRD-CA-10 | Cliente que estoura o tempo de resposta de PRD-NFR-03 tem a entrega marcada como falha e reagendada | `[09:42] Diego` |
| PRD-CA-11 | Aviso acima de 64 KB não é enviado e fica registrado como erro | `[09:24] Larissa` |
| PRD-CA-12 | O histórico de um webhook atende PRD-FR-09 e respeita o limite de PRD-NFR-13 | `[09:34] Marcos` |
| PRD-CA-13 | Revisão de segurança da Sofia concluída antes do deploy | `[09:46] Sofia` |
| PRD-CA-14 | Portal do desenvolvedor publicado com integração, validação de assinatura e deduplicação | `[09:26] Marcos` |

Critérios técnicos detalhados: [FDD](FDD.md#critérios-de-aceite-técnicos).

## Estratégia de testes e validação

- **Testes ponta a ponta** da integração com a mudança de status de pedidos, previstos na estimativa da Larissa (`[09:46] Larissa`). Cobrem PRD-CA-01 a PRD-CA-12, inclusive o caso de a mudança de status não acontecer sem o aviso (PRD-CA-09). Detalhe técnico no [FDD](FDD.md#critérios-de-aceite-técnicos).
- **Revisão de segurança** de pelo menos 2 dias úteis antes do deploy, com foco em HMAC e geração de secret (`[09:46] Sofia`). Cobre PRD-CA-04, PRD-CA-05 e PRD-RISK-04.
- **Revisão do design** com Bruno e Diego antes de começar a codar (`[09:50] Larissa`).
- **Validação com os clientes:** Marcos atualiza os clientes e confirma o prazo (`[09:47] Marcos`, `[09:49] Marcos`). [LACUNA: a reunião não definiu piloto nem homologação com os 3 clientes.]
- Teste de carga não foi discutido na reunião e não faz parte desta estratégia.

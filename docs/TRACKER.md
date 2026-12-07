# Tracker de rastreabilidade

Referência cruzada de cada item registrado no pacote de design docs com a sua origem: uma fala da reunião ([`TRANSCRICAO.md`](../TRANSCRICAO.md)) ou um arquivo do código existente. Serve para conferir que nada foi inventado: item sem localização possível saiu dos documentos.

Legenda:
- **ID**: o mesmo identificador que aparece no documento (ex.: `PRD-FR-03`, `RFC-QA-05`, `ADR-002-ALT-01`, `FDD-INT-04`, `WEBHOOK_NOT_FOUND`).
- **Fonte**: `TRANSCRICAO` (Localização = `[hh:mm] Nome` da fala que sustenta ou fecha o item) ou `CODIGO` (Localização = caminho de arquivo que existe no repositório).
- **Tipo `Proposta`**: detalhe que o FDD precisou definir e a reunião não decidiu; a Localização aponta a fala que criou a necessidade. Nunca aparece como `Decisão`.
- Arquivos que ainda não existem (o entry-point do worker, o módulo de webhooks) têm sempre Fonte `TRANSCRICAO`.
- Itens que precisam das duas fontes aparecem em duas linhas com o mesmo ID.

Resumo: **411 linhas**, 348 com Fonte `TRANSCRICAO` (84%) e 63 com Fonte `CODIGO`. Ordem: PRD, RFC, ADRs, FDD.

### docs/PRD.md, Resumo e contexto da feature

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-CTX-01 | `docs/PRD.md` | Contexto | Plataforma passa a avisar clientes B2B por URL cadastrada a cada mudança de status de pedido | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | `docs/PRD.md` | Contexto | Aviso em "tempo real" para o cliente, meta detalhada em PRD-NFR-01 | TRANSCRICAO | [09:02] Marcos |
| PRD-CTX-03 | `docs/PRD.md` | Restrição | Comunicação só de saída: a plataforma envia, o cliente recebe | TRANSCRICAO | [09:02] Marcos |
| PRD-CTX-04 | `docs/PRD.md` | Contexto | Aviso assinado para o cliente confirmar origem e integridade | TRANSCRICAO | [09:19] Sofia |
| PRD-CTX-05 | `docs/PRD.md` | Restrição | Gestão só pela API nesta fase, sem tela | TRANSCRICAO | [09:40] Larissa |

### docs/PRD.md, Problema e motivação

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-CTX-06 | `docs/PRD.md` | Contexto | Pedido formal de Atlas Comercial, MaxDistribuição e Nova Cargo para serem notificados | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-07 | `docs/PRD.md` | Contexto | Consulta periódica à listagem de pedidos deixa a integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-07 | `docs/PRD.md` | Contexto | Listagem de pedidos (GET /orders) que os clientes consultam hoje | CODIGO | src/modules/orders/order.routes.ts |
| PRD-CTX-08 | `docs/PRD.md` | Contexto | Clientes não querem ficar atualizando manualmente | TRANSCRICAO | [09:02] Marcos |
| PRD-CTX-09 | `docs/PRD.md` | Risco | Atlas pode migrar para concorrente se a entrega atrasar | TRANSCRICAO | [09:00] Marcos |

### docs/PRD.md, Público-alvo e cenários de uso

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-CEN-01 | `docs/PRD.md` | Público-alvo | Equipes de integração dos clientes recebem avisos e descartam duplicatas pelo identificador do evento | TRANSCRICAO | [09:25] Diego |
| PRD-CEN-02 | `docs/PRD.md` | Público-alvo | Usuários da plataforma que representam o cliente cadastram webhooks pela API autenticada | TRANSCRICAO | [09:32] Marcos |
| PRD-CEN-03 | `docs/PRD.md` | Público-alvo | Administradores reprocessam avisos que esgotaram as tentativas | TRANSCRICAO | [09:36] Sofia |
| PRD-CEN-04 | `docs/PRD.md` | Cenário de uso | Cadastro com filtro de status (SHIPPED e DELIVERED) | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-05 | `docs/PRD.md` | Cenário de uso | Aviso em tempo real validado e deduplicado pelo cliente | TRANSCRICAO | [09:02] Marcos |
| PRD-CEN-06 | `docs/PRD.md` | Cenário de uso | Manutenção planejada de duas horas coberta pelas retentativas | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-07 | `docs/PRD.md` | Cenário de uso | Secret vazada: cliente pede nova e tem 24 horas para trocar | TRANSCRICAO | [09:21] Sofia |
| PRD-CEN-08 | `docs/PRD.md` | Cenário de uso | Queda de quase 15 horas ou mais: aviso sai das retentativas e admin reprocessa | TRANSCRICAO | [09:17] Marcos |
| PRD-CEN-09 | `docs/PRD.md` | Cenário de uso | Cliente consulta envios recentes para investigar falhas e tempo de resposta | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-10 | `docs/PRD.md` | Cenário de uso | Cliente com vários cadastros identifica qual webhook gerou o aviso | TRANSCRICAO | [09:44] Sofia |

### docs/PRD.md, Objetivos e métricas de sucesso

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-OBJ-01 | `docs/PRD.md` | Métrica | Latência da notificação abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | `docs/PRD.md` | Métrica | Os 3 clientes solicitantes recebendo avisos em produção | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-03 | `docs/PRD.md` | Métrica | Entrega até o fim de novembro, estimada em 3 sprints com revisão de segurança | TRANSCRICAO | [09:45] Marcos |
| PRD-OBJ-04 | `docs/PRD.md` | Métrica | Retentativas cobrem janela de quase 15 horas | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-05 | `docs/PRD.md` | Métrica | Reduzir a consulta periódica dos clientes (lacuna: sem número nem linha de base) | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-06 | `docs/PRD.md` | Métrica | Medir falhas repetidas antes de decidir o aviso por e-mail (lacuna: sem meta) | TRANSCRICAO | [09:37] Larissa |

### docs/PRD.md, Escopo, Fora de escopo

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-ESC-01 | `docs/PRD.md` | Fora de escopo | Aviso por e-mail em falhas repetidas, adiado para a próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-ESC-02 | `docs/PRD.md` | Fora de escopo | Painel visual para o cliente, projeto separado do time de frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-ESC-03 | `docs/PRD.md` | Fora de escopo | Rate limiting de envio por cliente, observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| PRD-ESC-04 | `docs/PRD.md` | Fora de escopo | Garantia de ordem global entre pedidos, os clientes nunca pediram | TRANSCRICAO | [09:14] Marcos |
| PRD-ESC-05 | `docs/PRD.md` | Fora de escopo | Vários workers em paralelo, problema do futuro | TRANSCRICAO | [09:13] Diego |
| PRD-ESC-06 | `docs/PRD.md` | Fora de escopo | Arquivamento dos avisos entregues após cerca de 30 dias | TRANSCRICAO | [09:08] Diego |
| PRD-ESC-07 | `docs/PRD.md` | Fora de escopo | Webhooks de entrada (cliente enviando para a plataforma) | TRANSCRICAO | [09:02] Marcos |
| PRD-ESC-08 | `docs/PRD.md` | Alternativa descartada | Entrega exactly-once, exige coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |

### docs/PRD.md, Requisitos funcionais

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastro de webhook com URL e lista de status;  secret gerada e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Edição de webhook cadastrado | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Remoção de webhook cadastrado | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Listagem dos webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Cada webhook recebe só os status escolhidos | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Status de pedido existentes que podem ser escolhidos no filtro | CODIGO | src/modules/orders/order.status.ts |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Aviso assinado a cada mudança de status de pedido | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Aviso com dados básicos do pedido e da transição, sem a lista de itens | TRANSCRICAO | [09:43] Diego |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Campos do pedido usados no aviso (orderNumber, customerId, totalCents) | CODIGO | prisma/schema.prisma |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Rotação de secret pela API com 24 horas de convivência da anterior | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Histórico dos envios recentes com resultado, conteúdo, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Retentativa automática e guarda do aviso após esgotar as tentativas | TRANSCRICAO | [09:15] Diego |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Reprocessamento manual por admin devolve o aviso à fila de envio | TRANSCRICAO | [09:18] Diego |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Reprocessamento registra quem o fez, para auditoria | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-13 | `docs/PRD.md` | Requisito Funcional | Identificador único por evento, igual em todas as entregas | TRANSCRICAO | [09:25] Diego |
| PRD-FR-14 | `docs/PRD.md` | Requisito Funcional | Aviso identifica o cadastro de webhook que o originou | TRANSCRICAO | [09:44] Sofia |
| PRD-FR-15 | `docs/PRD.md` | Requisito Funcional | CRUD aberto a qualquer role autenticada, por enquanto | TRANSCRICAO | [09:37] Sofia |
| PRD-FR-15 | `docs/PRD.md` | Requisito Funcional | Autenticação JWT existente que protege as rotas | CODIGO | src/middlewares/auth.middleware.ts |

### docs/PRD.md, Requisitos não funcionais

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Aviso em menos de 10 segundos desde a confirmação da mudança | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Mudança de status não espera o cliente;  cliente lento não atrasa outros pedidos | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Transação atual de mudança de status, já pesada | CODIGO | src/modules/orders/order.service.ts |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Timeout de 10 segundos conta como falha e gera retentativa | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | Sem mudança de status sem aviso registrado na mesma transação | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | Método changeStatus com a transação que receberá o registro do aviso | CODIGO | src/modules/orders/order.service.ts |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | Envio inicial + 5 retentativas (1m, 5m, 30m, 2h, 12h) e depois fila de falhas | TRANSCRICAO | [09:17] Larissa |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | Entrega pelo menos uma vez;  cliente deve tolerar duplicatas | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | Ordem só dentro do mesmo pedido e com worker único | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-08 | `docs/PRD.md` | Requisito Não Funcional | Aviso reflete o pedido no momento da mudança | TRANSCRICAO | [09:52] Larissa |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | HMAC-SHA256 sobre o corpo com secret única por webhook | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Só URLs https;  http recusado com erro de validação | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Validação por schema Zod já usada nas rotas | CODIGO | src/middlewares/validate.middleware.ts |
| PRD-NFR-11 | `docs/PRD.md` | Requisito Não Funcional | Reprocessar a fila de falhas é exclusivo de ADMIN | TRANSCRICAO | [09:36] Sofia |
| PRD-NFR-11 | `docs/PRD.md` | Requisito Não Funcional | requireRole existente, reaproveitado para exigir ADMIN | CODIGO | src/middlewares/auth.middleware.ts |
| PRD-NFR-12 | `docs/PRD.md` | Requisito Não Funcional | Aviso acima de 64 KB não é enviado e gera erro | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-13 | `docs/PRD.md` | Requisito Não Funcional | Histórico limitado aos 100 envios mais recentes por webhook | TRANSCRICAO | [09:34] Marcos |
| PRD-NFR-14 | `docs/PRD.md` | Restrição | Sem infraestrutura nova para o time pequeno manter | TRANSCRICAO | [09:07] Diego |
| PRD-NFR-14 | `docs/PRD.md` | Restrição | MySQL já existente no ambiente do projeto | CODIGO | docker-compose.yml |
| PRD-NFR-15 | `docs/PRD.md` | Restrição | Seguir os padrões atuais do projeto | TRANSCRICAO | [09:30] Larissa |
| PRD-NFR-15 | `docs/PRD.md` | Restrição | Padrão AppError com códigos de erro | CODIGO | src/shared/errors/app-error.ts |
| PRD-NFR-15 | `docs/PRD.md` | Restrição | Middleware de erro centralizado existente | CODIGO | src/middlewares/error.middleware.ts |

### docs/PRD.md, Decisões e trade-offs principais

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-DEC-01 | `docs/PRD.md` | Decisão | Outbox no MySQL na mesma transação da mudança de status, ao custo de a falha no registro bloquear a mudança | TRANSCRICAO | [09:08] Larissa |
| PRD-DEC-01 | `docs/PRD.md` | Decisão | Transação de mudança de status onde entra a outbox | CODIGO | src/modules/orders/order.service.ts |
| PRD-DEC-02 | `docs/PRD.md` | Decisão | Worker único em processo separado com leitura a cada 2 s, sem escala horizontal | TRANSCRICAO | [09:10] Larissa |
| PRD-DEC-03 | `docs/PRD.md` | Decisão | 5 retentativas com backoff e fila de falhas à parte, reprocessamento manual depois | TRANSCRICAO | [09:17] Larissa |
| PRD-DEC-04 | `docs/PRD.md` | Decisão | HMAC-SHA256 com secret por webhook e rotação de 24 horas | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-05 | `docs/PRD.md` | Decisão | Entrega pelo menos uma vez com identificador por evento, cliente deduplica | TRANSCRICAO | [09:26] Larissa |
| PRD-DEC-06 | `docs/PRD.md` | Decisão | Reuso dos padrões existentes do projeto | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-06 | `docs/PRD.md` | Decisão | Logger Pino já usado no projeto | CODIGO | src/shared/logger/index.ts |
| PRD-DEC-07 | `docs/PRD.md` | Decisão | Conteúdo do aviso congelado no registro (snapshot) | TRANSCRICAO | [09:52] Bruno |
| PRD-DEC-07 | `docs/PRD.md` | Decisão | Filtro de status aplicado no registro do aviso, economizando linhas | TRANSCRICAO | [09:34] Bruno |

### docs/PRD.md, Dependências

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Revisão de segurança da Sofia, ao menos 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Documentação de integração e deduplicação no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Clientes validam a assinatura do lado deles | TRANSCRICAO | [09:20] Sofia |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Clientes descartam duplicatas do lado deles | TRANSCRICAO | [09:25] Sofia |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Usuários que representam cada cliente, autenticados no sistema atual | TRANSCRICAO | [09:32] Marcos |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Autenticação JWT atual dos usuários da plataforma | CODIGO | src/middlewares/auth.middleware.ts |
| PRD-DEP-05 | `docs/PRD.md` | Dependência | Marcos confirma o prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-06 | `docs/PRD.md` | Dependência | Sessão de revisão do design com Bruno e Diego antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-07 | `docs/PRD.md` | Dependência | Worker como processo a mais em cada ambiente | TRANSCRICAO | [09:11] Diego |
| PRD-DEP-07 | `docs/PRD.md` | Dependência | Configuração do Prisma client que o worker instancia no mesmo banco | CODIGO | src/config/database.ts |
| PRD-DEP-08 | `docs/PRD.md` | Questão em aberto | Decisões pendentes que mudam o portal, como customer no corpo ou no caminho | TRANSCRICAO | [09:32] Larissa |

### docs/PRD.md, Riscos e mitigação

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-RISK-01 | `docs/PRD.md` | Risco | Atraso no prazo da Atlas e perda do cliente para concorrente | TRANSCRICAO | [09:00] Marcos |
| PRD-RISK-02 | `docs/PRD.md` | Risco | Cliente que não deduplica processa o mesmo aviso duas vezes | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-03 | `docs/PRD.md` | Risco | Vazamento da secret de um cliente | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-04 | `docs/PRD.md` | Risco | Cadastro aberto a qualquer role autenticada, por enquanto | TRANSCRICAO | [09:37] Sofia |
| PRD-RISK-04 | `docs/PRD.md` | Risco | Usuário não tem ligação com customer, então qualquer autenticado configuraria webhook de qualquer customer | CODIGO | prisma/schema.prisma |
| PRD-RISK-05 | `docs/PRD.md` | Risco | Cliente fora do ar por mais de quase 15 horas deixa de receber automaticamente | TRANSCRICAO | [09:17] Marcos |
| PRD-RISK-06 | `docs/PRD.md` | Risco | Rajada de avisos sem limite de taxa | TRANSCRICAO | [09:38] Diego |
| PRD-RISK-07 | `docs/PRD.md` | Risco | Falha no registro do aviso bloqueia a mudança de status | TRANSCRICAO | [09:40] Bruno |
| PRD-RISK-07 | `docs/PRD.md` | Risco | changeStatus é a operação central que passa a depender do registro | CODIGO | src/modules/orders/order.service.ts |

### docs/PRD.md, Critérios de aceitação

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-CA-01 | `docs/PRD.md` | Critério de aceite | Mudança para status escolhido atende a latência de PRD-NFR-01 | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-02 | `docs/PRD.md` | Critério de aceite | Status fora da lista do webhook não gera aviso | TRANSCRICAO | [09:33] Marcos |
| PRD-CA-03 | `docs/PRD.md` | Critério de aceite | URL http recusada;  https aceita com secret na resposta | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-04 | `docs/PRD.md` | Critério de aceite | Assinatura HMAC-SHA256 valida;  corpo alterado não valida | TRANSCRICAO | [09:20] Sofia |
| PRD-CA-05 | `docs/PRD.md` | Critério de aceite | Secret antiga continua validando por 24 horas após rotação | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-06 | `docs/PRD.md` | Critério de aceite | Endpoint fora do ar segue as 5 retentativas e vai para a fila de falhas | TRANSCRICAO | [09:17] Larissa |
| PRD-CA-07 | `docs/PRD.md` | Critério de aceite | Reprocessamento por ADMIN volta à fila e registra o usuário;  outros são recusados | TRANSCRICAO | [09:36] Sofia |
| PRD-CA-08 | `docs/PRD.md` | Critério de aceite | Duas entregas do mesmo evento trazem o mesmo identificador | TRANSCRICAO | [09:25] Diego |
| PRD-CA-09 | `docs/PRD.md` | Critério de aceite | Falha no registro do aviso impede a mudança de status | TRANSCRICAO | [09:40] Bruno |
| PRD-CA-10 | `docs/PRD.md` | Critério de aceite | Timeout de PRD-NFR-03 marca falha e reagenda | TRANSCRICAO | [09:42] Diego |
| PRD-CA-11 | `docs/PRD.md` | Critério de aceite | Aviso acima de 64 KB não é enviado e fica como erro | TRANSCRICAO | [09:24] Larissa |
| PRD-CA-12 | `docs/PRD.md` | Critério de aceite | Histórico atende PRD-FR-09 com limite de PRD-NFR-13 | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-13 | `docs/PRD.md` | Critério de aceite | Revisão de segurança concluída antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-CA-14 | `docs/PRD.md` | Critério de aceite | Portal do desenvolvedor publicado com integração, assinatura e deduplicação | TRANSCRICAO | [09:26] Marcos |

### docs/RFC.md

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| RFC-ALT-01 | `docs/RFC.md` | Alternativa descartada | Envio síncrono no service de orders: cliente lento trava mudanças de status | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa descartada | Redis Streams ou fila externa: overengineering para time pequeno | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa descartada | Trigger do banco ou LISTEN/NOTIFY: MySQL sem listener nativo; polling de 2 s atende | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa descartada | Exactly-once: exigiria coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa descartada | Secret global da plataforma: se vaza uma, vaza tudo | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-06 | `docs/RFC.md` | Alternativa descartada | 3 tentativas: retentaria três vezes em 30 min e mataria | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-06 | `docs/RFC.md` | Alternativa descartada | Retry indefinido: evento pendurado para sempre | TRANSCRICAO | [09:15] Diego |
| RFC-QA-01 | `docs/RFC.md` | Questão em aberto | Limitar a taxa de envio por cliente? Observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| RFC-QA-02 | `docs/RFC.md` | Questão em aberto | Avisar o cliente por e-mail quando o webhook falha repetidamente? Próxima fase | TRANSCRICAO | [09:37] Larissa |
| RFC-QA-03 | `docs/RFC.md` | Questão em aberto | Escalar para vários workers: particionar por pedido ou lock pessimista? | TRANSCRICAO | [09:13] Diego |
| RFC-QA-04 | `docs/RFC.md` | Questão em aberto | Endurecer as permissões do cadastro, hoje aberto a qualquer role autenticada? | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-05 | `docs/RFC.md` | Questão em aberto | O customer do webhook vem no body ou no path? | TRANSCRICAO | [09:32] Larissa |
| RFC-QA-06 | `docs/RFC.md` | Questão em aberto | As 5 tentativas contam o envio inicial? | TRANSCRICAO | [09:48] Larissa |
| RFC-QA-07 | `docs/RFC.md` | Questão em aberto | Qual secret assina durante as 24 h de convivência da rotação? | TRANSCRICAO | [09:21] Sofia |
| RFC-QA-08 | `docs/RFC.md` | Questão em aberto | Outbox com uma linha por evento ou por webhook interessado? | TRANSCRICAO | [09:25] Diego |
| RFC-QA-09 | `docs/RFC.md` | Questão em aberto | O replay da DLQ preserva o X-Event-Id original? | TRANSCRICAO | [09:18] Diego |
| RFC-QA-10 | `docs/RFC.md` | Questão em aberto | Uma retentativa segura os eventos seguintes do mesmo pedido? | TRANSCRICAO | [09:12] Diego |
| RFC-QA-11 | `docs/RFC.md` | Questão em aberto | A criação de pedido (PENDING, sem changeStatus) gera evento? | TRANSCRICAO | [09:40] Bruno |
| RFC-QA-11 | `docs/RFC.md` | Questão em aberto | create do OrderService também grava histórico, fora de changeStatus | CODIGO | src/modules/orders/order.service.ts |
| RFC-QA-12 | `docs/RFC.md` | Questão em aberto | O X-Timestamp entra na assinatura? | TRANSCRICAO | [09:44] Diego |
| RFC-QA-13 | `docs/RFC.md` | Questão em aberto | Como o ADMIN descobre o id do item da DLQ para o replay? | TRANSCRICAO | [09:18] Diego |
| RFC-IMP-01 | `docs/RFC.md` | Trade-off | Clientes recebem abaixo de 10 s, mas passam a validar a assinatura | TRANSCRICAO | [09:20] Sofia |
| RFC-IMP-01 | `docs/RFC.md` | Trade-off | Clientes passam a deduplicar os eventos | TRANSCRICAO | [09:25] Sofia |
| RFC-IMP-02 | `docs/RFC.md` | Trade-off | Time ganha mais um processo por ambiente, com PrismaClient próprio | TRANSCRICAO | [09:30] Bruno |
| RFC-IMP-03 | `docs/RFC.md` | Trade-off | Transação de changeStatus ganha uma escrita e é desfeita se a outbox falhar | TRANSCRICAO | [09:40] Bruno |
| RFC-IMP-03 | `docs/RFC.md` | Trade-off | Transação de changeStatus que recebe a escrita na outbox | CODIGO | src/modules/orders/order.service.ts |
| RFC-RISK-03 | `docs/RFC.md` | Risco | Duplicatas em cliente que não deduplica | TRANSCRICAO | [09:25] Sofia |
| RFC-RISK-04 | `docs/RFC.md` | Risco | Falha na outbox desfaz a mudança de status, consequência aceita | TRANSCRICAO | [09:40] Bruno |
| RFC-RISK-05 | `docs/RFC.md` | Risco | Ordem perdida ao escalar para vários workers | TRANSCRICAO | [09:12] Diego |
| RFC-RISK-08 | `docs/RFC.md` | Risco | Latência de até ~2 s a mais por evento, pelo polling; aceita, fica dentro da meta de 10 s | TRANSCRICAO | [09:10] Larissa |
| RFC-RISK-09 | `docs/RFC.md` | Risco | Worker abre pool de conexões próprio no mesmo MySQL; não discutido, avaliar o total de conexões na revisão | TRANSCRICAO | [09:30] Bruno |

### docs/adrs/ADR-001-outbox-transacional-no-mysql.md

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-001 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Decisão | Outbox no MySQL existente, evento gravado em webhook_outbox na mesma transação de changeStatus | TRANSCRICAO | [09:08] Larissa |
| ADR-001 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Decisão | Mesma transação garante que commit registra o evento e rollback o descarta | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT-01 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Alternativa descartada | Envio HTTP síncrono no service de orders: cliente lento trava mudanças de status e cliente fora do ar exigiria rollback | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-02 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Alternativa descartada | Redis Streams ou fila externa: mais infra para time pequeno, overengineering | TRANSCRICAO | [09:07] Diego |
| ADR-001-CONS-01 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Trade-off | Falha ao inserir na outbox desfaz a mudança de status (rollback conjunto) | TRANSCRICAO | [09:40] Bruno |
| ADR-001-CONS-02 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Trade-off | A transação de changeStatus, já pesada, ganha mais uma escrita | TRANSCRICAO | [09:04] Bruno |
| ADR-001-CONS-03 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Trade-off | Entrega deixa de ser imediata: ciclo do worker acrescenta até ~2 s, aceito | TRANSCRICAO | [09:10] Larissa |
| ADR-001-CONS-04 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Trade-off | Tabela cresce com o volume; arquivamento das entregues (~30 dias) fora do escopo | TRANSCRICAO | [09:08] Diego |
| ADR-001-CONS-05 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Trade-off | Desempenho da leitura depende de índice em status e created_at e de lote pequeno | TRANSCRICAO | [09:08] Diego |
| ADR-001-CONS-06 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Trade-off | Troca entrega imediata por consistência garantida entre status e evento | TRANSCRICAO | [09:41] Diego |
| ADR-001-COD-01 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Integração | Ponto de inserção: changeStatus (e create, que também grava histórico) do OrderService | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-COD-02 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Restrição | Regras de estoque por transição executadas na mesma transação | CODIGO | src/modules/orders/order.status.ts |
| ADR-001-COD-03 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Restrição | Datasource do projeto é MySQL | CODIGO | prisma/schema.prisma |
| ADR-001-COD-04 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Restrição | Infra atual sobe só MySQL 8.0, sem broker | CODIGO | docker-compose.yml |

### docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-002 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Decisão | Worker em polling a cada 2 s; latência mínima de 2 s no pior caso aceita | TRANSCRICAO | [09:10] Larissa |
| ADR-002 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Decisão | Worker roda em processo separado da API, nunca na mesma instância | TRANSCRICAO | [09:11] Diego |
| ADR-002 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Decisão | Novo entry-point ao lado de src/server.ts com script npm run worker | TRANSCRICAO | [09:11] Larissa |
| ADR-002 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Proposta | Worker importa o singleton prisma de database.ts (derivada do código); cada processo carrega sua própria instância | TRANSCRICAO | [09:30] Bruno |
| ADR-002 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Decisão | Um único worker, ordem implícita por pedido via created_at da outbox | TRANSCRICAO | [09:12] Diego |
| ADR-002-ALT-01 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Alternativa descartada | Trigger do banco ou LISTEN/NOTIFY: MySQL não tem listener nativo e trigger não avisa processo externo | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-02 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Alternativa descartada | Worker dentro do processo da API: reinício da API perderia o worker | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-03 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Fora de escopo | Vários workers em paralelo (adiado, não descartado): particionar por pedido ou lock é problema do futuro | TRANSCRICAO | [09:13] Diego |
| ADR-002-CONS-01 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Trade-off | Polling acrescenta até ~2 s entre o commit e o início do envio | TRANSCRICAO | [09:10] Larissa |
| ADR-002-CONS-02 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Trade-off | Worker consulta o banco a cada 2 s mesmo sem eventos pendentes (derivada) | TRANSCRICAO | [09:09] Diego |
| ADR-002-CONS-03 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Trade-off | Um único worker limita a vazão e impede escalar sem perder a ordem | TRANSCRICAO | [09:12] Diego |
| ADR-002-CONS-04 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Trade-off | Ordenação só por pedido e só com um worker; sem ordenação global | TRANSCRICAO | [09:13] Larissa |
| ADR-002-CONS-05 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Trade-off | Mais um processo por ambiente, com pool próprio no mesmo MySQL | TRANSCRICAO | [09:11] Diego |
| ADR-002-CONS-06 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Questão em aberto | Lacuna: retentativa de um evento pode ser ultrapassada por evento posterior do mesmo pedido | TRANSCRICAO | [09:12] Diego |
| ADR-002-CONS-07 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Questão em aberto | Lacuna: destino de evento em processando se o worker cair, e quem reinicia o worker | TRANSCRICAO | [09:08] Diego |
| ADR-002-CONS-08 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Trade-off | Troca reatividade e escala horizontal por simplicidade operacional e ordem por pedido | TRANSCRICAO | [09:13] Larissa |
| ADR-002-COD-01 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Integração | Entry-point atual (buildApp, listen, SIGINT/SIGTERM) serve de molde ao worker | CODIGO | src/server.ts |
| ADR-002-COD-02 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Integração | createPrismaClient() e singleton prisma; o worker importa o singleton, sem nova chamada à fábrica | CODIGO | src/config/database.ts |
| ADR-002-COD-03 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Restrição | DATABASE_URL validada no env, compartilhada pelos dois processos | CODIGO | src/config/env.ts |
| ADR-002-COD-04 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Restrição | Banco MySQL, sem listener nativo | CODIGO | prisma/schema.prisma |
| ADR-002-COD-05 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Integração | Scripts npm onde entra o script do worker | CODIGO | package.json |

### docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Decisão (leitura adotada, RFC-QA-06) | Envio inicial + 5 retentativas (leitura adotada de "5 tentativas") com backoff 1m/5m/30m/2h/12h, depois DLQ | TRANSCRICAO | [09:17] Larissa |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Decisão | DLQ em tabela webhook_dead_letter com payload, motivo e timestamp; replay manual que recoloca na outbox | TRANSCRICAO | [09:18] Diego |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Decisão | Replay exige role ADMIN com requireRole existente | TRANSCRICAO | [09:36] Larissa |
| ADR-003-ALT-01 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Alternativa descartada | 3 tentativas: retentaria três vezes em 30 min e não cobriria manutenção de 2 h | TRANSCRICAO | [09:16] Diego |
| ADR-003-ALT-02 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Alternativa descartada | Retry indefinido com backoff: evento pendurado para sempre se o cliente sumiu | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-03 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Alternativa descartada | Marcar failed na própria outbox: tabela separada deixa a leitura da outbox mais limpa e serve de evidência | TRANSCRICAO | [09:18] Diego |
| ADR-003-CONS-01 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Trade-off | Cliente fora por mais de ~15 h perde a entrega automática; só replay por ADMIN | TRANSCRICAO | [09:17] Marcos |
| ADR-003-CONS-02 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Trade-off | Ninguém avisa o cliente de falhas repetidas; e-mail adiado para a próxima fase | TRANSCRICAO | [09:37] Larissa |
| ADR-003-CONS-03 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Trade-off | Cada retentativa é reenvio do mesmo evento; cliente pode receber duplicata | TRANSCRICAO | [09:24] Diego |
| ADR-003-CONS-04 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Trade-off | Duas tabelas para manter; destino da linha da outbox após ir para a DLQ indefinido | TRANSCRICAO | [09:18] Diego |
| ADR-003-CONS-05 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Questão em aberto | Contagem (envio inicial + 5 retentativas) depende de confirmação formal | TRANSCRICAO | [09:48] Larissa |
| ADR-003-CONS-06 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Trade-off | Troca entrega mais demorada e intervenção manual por não perder evento em indisponibilidades comuns | TRANSCRICAO | [09:17] Marcos |

### docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-004 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | HMAC-SHA256 sobre o corpo, secret por endpoint, rotação com 24 h de convivência | TRANSCRICAO | [09:22] Sofia |
| ADR-004 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Assinatura no header X-Signature | TRANSCRICAO | [09:20] Sofia |
| ADR-004 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Secret gerada pela plataforma e devolvida na criação do webhook | TRANSCRICAO | [09:31] Marcos |
| ADR-004-ALT-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Alternativa descartada | Secret global da plataforma: se vaza uma, vaza tudo | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Alternativa descartada | Rotação sem convivência (derivada): cliente precisa de tempo para migrar | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CONS-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | X-Timestamp fora da assinatura não protege sozinho contra replay de requisição capturada | TRANSCRICAO | [09:44] Diego |
| ADR-004-CONS-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | HMAC exige guardar a secret de forma recuperável, não só hash (derivada) | TRANSCRICAO | [09:20] Sofia |
| ADR-004-CONS-03 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | Duas secrets válidas por endpoint durante as 24 h de rotação | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CONS-04 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | Verificação é do cliente; quem não valida fica sem a proteção | TRANSCRICAO | [09:20] Sofia |
| ADR-004-CONS-05 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Restrição | Deploy depende de pelo menos 2 dias úteis de revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| ADR-004-CONS-06 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | Troca simplicidade por isolamento de vazamento e rotação sem interrupção | TRANSCRICAO | [09:22] Diego |

### docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-005 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | At-least-once com X-Event-Id para dedup do lado do cliente | TRANSCRICAO | [09:26] Larissa |
| ADR-005 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | X-Event-Id é UUID gerado na entrada da outbox, único por evento | TRANSCRICAO | [09:25] Diego |
| ADR-005-ALT-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa descartada | Exactly-once: exigiria coordenação dos dois lados, muito mais complexo | TRANSCRICAO | [09:25] Diego |
| ADR-005-CONS-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | Joga a responsabilidade de deduplicar para o cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-005-CONS-02 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Dependência | Mitigação depende de documentação em destaque no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| ADR-005-CONS-03 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | X-Timestamp muda a cada envio; dedup pelo X-Event-Id, não pela requisição (derivada) | TRANSCRICAO | [09:44] Diego |
| ADR-005-CONS-04 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Questão em aberto | Replay da DLQ preserva o X-Event-Id? e semântica de único por evento pendentes | TRANSCRICAO | [09:18] Diego |
| ADR-005-CONS-05 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | Troca exactly-once pelo modelo de Stripe e GitHub; custo de dedup vai para o cliente | TRANSCRICAO | [09:25] Diego |

### docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Decisão | Reuso máximo: AppError, Pino, middleware de erro, padrão de módulos, schemas Zod e códigos de erro | TRANSCRICAO | [09:30] Larissa |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Decisão | Novo módulo webhooks (a criar em src/modules/) no padrão controller/service/repository/routes/schemas | TRANSCRICAO | [09:27] Bruno |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Decisão | Códigos de erro com prefixo WEBHOOK_ | TRANSCRICAO | [09:29] Larissa |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Decisão | publishWebhookEvent(tx, order, fromStatus, toStatus) chamada por changeStatus | TRANSCRICAO | [09:41] Bruno |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Decisão | UUID nas tabelas novas, como o resto do projeto | TRANSCRICAO | [09:51] Larissa |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Proposta | Regra https em schema Zod do módulo com .refine; validate da rota só checa o formato; service chama safeParse e lança WEBHOOK_INVALID_URL (derivada do código) | TRANSCRICAO | [09:23] Sofia |
| ADR-006-ALT-01 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Alternativa descartada | Injetar o repository de webhook inteiro no OrderService: basta função pura recebendo o tx | TRANSCRICAO | [09:41] Diego |
| ADR-006-ALT-02 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Alternativa descartada | ID auto incremental na outbox: tudo é uuid | TRANSCRICAO | [09:51] Larissa |
| ADR-006-ALT-03 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Alternativa descartada | Worker usar o mesmo PrismaClient da API: PrismaClient é por processo | TRANSCRICAO | [09:30] Bruno |
| ADR-006-CONS-01 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Trade-off | Códigos WEBHOOK_ exigem classes novas estendendo AppError | TRANSCRICAO | [09:28] Bruno |
| ADR-006-CONS-01 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Trade-off | NotFoundError tem código fixo NOT_FOUND, então WEBHOOK_NOT_FOUND pede classe nova | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-CONS-01 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Trade-off | Erro de schema Zod sai como VALIDATION_ERROR, não gera WEBHOOK_INVALID_URL sozinho | CODIGO | src/middlewares/validate.middleware.ts |
| ADR-006-CONS-02 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Trade-off | Middleware de erro só atende HTTP; falhas do worker tratadas e logadas no próprio worker | CODIGO | src/middlewares/error.middleware.ts |
| ADR-006-CONS-03 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Trade-off | Lista de redact do Pino não inclui secret; precisa ser ampliada | CODIGO | src/shared/logger/index.ts |
| ADR-006-CONS-04 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Trade-off | Duas instâncias de PrismaClient, cada uma com seu pool, contra o mesmo MySQL | TRANSCRICAO | [09:30] Bruno |
| ADR-006-CONS-05 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Trade-off | UUID não é sequencial; ordem de processamento da outbox depende da data de criação (derivada) | TRANSCRICAO | [09:51] Larissa |
| ADR-006-CONS-06 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Trade-off | Troca liberdade de desenho por consistência e velocidade num time pequeno | TRANSCRICAO | [09:30] Larissa |
| ADR-006-COD-01 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Restrição | Módulo de referência: service de orders, ao lado de controller, repository, routes e schemas na mesma pasta | CODIGO | src/modules/orders/order.service.ts |
| ADR-006-COD-02 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Restrição | Classe base AppError(message, statusCode, errorCode, details) | CODIGO | src/shared/errors/app-error.ts |
| ADR-006-COD-03 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Restrição | Erros específicos com código próprio (InvalidStatusTransitionError, InsufficientStockError) | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-COD-04 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Integração | Middleware converte AppError, ZodError e erros Prisma no corpo padrão | CODIGO | src/middlewares/error.middleware.ts |
| ADR-006-COD-05 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Restrição | Validação Zod devolve código genérico VALIDATION_ERROR | CODIGO | src/middlewares/validate.middleware.ts |
| ADR-006-COD-06 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Integração | authenticate e requireRole com roles ADMIN e OPERATOR, reusados no replay | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-006-COD-07 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Integração | Logger Pino do projeto, reusado pelo módulo e pelo worker | CODIGO | src/shared/logger/index.ts |
| ADR-006-COD-08 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Integração | Singleton prisma de database.ts, carregado como instância própria no processo do worker; createPrismaClient() não é chamada de novo | CODIGO | src/config/database.ts |
| ADR-006-COD-09 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Restrição | Entidades com ID UUID (@default(uuid()), Char(36)) | CODIGO | prisma/schema.prisma |

### docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-007 | `docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md` | Decisão | Snapshot: outbox guarda o payload já renderizado na inserção | TRANSCRICAO | [09:52] Bruno |
| ADR-007 | `docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md` | Decisão | Filtro na inserção: sem webhook do customer interessado no status, nem insere | TRANSCRICAO | [09:34] Bruno |
| ADR-007-ALT-01 | `docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md` | Alternativa descartada | Guardar só order_id e renderizar no envio: evento deixaria de refletir o estado da mudança | TRANSCRICAO | [09:52] Larissa |
| ADR-007-ALT-02 | `docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md` | Alternativa descartada | Filtrar só na hora do envio: filtrar na inserção economiza linha na tabela | TRANSCRICAO | [09:34] Bruno |
| ADR-007-CONS-01 | `docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md` | Trade-off | Mudança de filtro não afeta eventos já inseridos (derivada) | TRANSCRICAO | [09:34] Bruno |
| ADR-007-CONS-02 | `docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md` | Trade-off | Webhook cadastrado depois da mudança de status não recebe aquele evento (derivada) | TRANSCRICAO | [09:34] Bruno |
| ADR-007-CONS-03 | `docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md` | Trade-off | Transação de status passa a ler filtros e montar payload; erro nisso derruba a mudança | TRANSCRICAO | [09:40] Bruno |
| ADR-007-CONS-04 | `docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md` | Trade-off | Cada linha guarda o payload completo; tabela cresce mais | TRANSCRICAO | [09:52] Larissa |
| ADR-007-CONS-05 | `docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md` | Trade-off | Mudança no formato do payload não vale para eventos pendentes já gravados | TRANSCRICAO | [09:52] Larissa |
| ADR-007-CONS-06 | `docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md` | Trade-off | Troca flexibilidade no envio por fidelidade ao momento da mudança e outbox menor | TRANSCRICAO | [09:52] Larissa |
| ADR-007-COD-01 | `docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md` | Restrição | Enum OrderStatus é a base do filtro de status | CODIGO | prisma/schema.prisma |

### docs/FDD.md, Objetivos técnicos

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-OBJ-01 | `docs/FDD.md` | Requisito Não Funcional | Atomicidade: status muda se, e só se, há linha na outbox; falha na outbox desfaz a mudança | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-02 | `docs/FDD.md` | Requisito Não Funcional | Latência do commit ao primeiro envio HTTP abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBJ-03 | `docs/FDD.md` | Requisito Não Funcional | Entrega resiliente: timeout 10 s, envio inicial + 5 retentativas 1m/5m/30m/2h/12h, depois DLQ | TRANSCRICAO | [09:17] Larissa |
| FDD-OBJ-04 | `docs/FDD.md` | Requisito Não Funcional | Todo envio leva X-Signature HMAC-SHA256 do corpo, com secret única por endpoint | TRANSCRICAO | [09:22] Sofia |
| FDD-OBJ-05 | `docs/FDD.md` | Requisito Não Funcional | X-Event-Id estável entre retentativas e replay para deduplicação no cliente | TRANSCRICAO | [09:25] Diego |
| FDD-OBJ-06 | `docs/FDD.md` | Requisito Não Funcional | Com worker único, eventos de um pedido saem na ordem de criação na outbox | TRANSCRICAO | [09:12] Diego |
| FDD-OBJ-07 | `docs/FDD.md` | Requisito Não Funcional | Payload enxuto sem items; corpo acima de 64 KB não é enviado; fechar a lista em total_cents é proposta | TRANSCRICAO | [09:43] Diego |
| FDD-OBJ-08 | `docs/FDD.md` | Restrição | Reuso do código existente; erros WEBHOOK_* pelo middleware atual; nenhuma dependência nova é proposta | TRANSCRICAO | [09:30] Larissa |

### docs/FDD.md, Escopo e exclusões

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-ESC-09 | `docs/FDD.md` | Fora de escopo | Itens do pedido fora do payload; cliente consulta GET /orders/:id | TRANSCRICAO | [09:43] Diego |
| FDD-ESC-10 | `docs/FDD.md` | Fora de escopo | Criação do pedido (PENDING em create) não gera evento até decisão; escopo é changeStatus | TRANSCRICAO | [09:40] Bruno |
| FDD-ESC-11 | `docs/FDD.md` | Fora de escopo | Exclusão de pedido (delete) não gera evento; escopo é changeStatus | TRANSCRICAO | [09:40] Bruno |
| FDD-ESC-12 | `docs/FDD.md` | Fora de escopo | Permissão restrita por dono do customer no CRUD fica para mais pra frente | TRANSCRICAO | [09:37] Sofia |
| FDD-ESC-13 | `docs/FDD.md` | Proposta | Endpoint de listagem da DLQ fora desta entrega; ADMIN consulta a tabela até a decisão (só o replay foi pedido) | TRANSCRICAO | [09:18] Diego |

### docs/FDD.md, Fluxos detalhados

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-FLUXO-01 | `docs/FDD.md` | Decisão | Criação do evento: publishWebhookEvent(tx, ...) na transação de changeStatus, filtra por status e insere snapshot (uma linha por webhook é proposta) | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-02 | `docs/FDD.md` | Decisão | Worker em processo separado: polling a cada 2 s, lote pequeno, mais antigos primeiro, envio em sequência | TRANSCRICAO | [09:10] Larissa |
| FDD-FLUXO-02 | `docs/FDD.md` | Proposta | Inicialização do worker com o singleton prisma de database.ts, instância própria do processo, sem createPrismaClient() | TRANSCRICAO | [09:30] Bruno |
| FDD-FLUXO-03 | `docs/FDD.md` | Decisão (leitura adotada, RFC-QA-06) | Retry: attempts += 1, FAILED com nextAttemptAt pelo BACKOFF; na 6ª falha vai para DLQ | TRANSCRICAO | [09:17] Larissa |
| FDD-FLUXO-04 | `docs/FDD.md` | Decisão | Ida para DLQ: insere em webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-04 | `docs/FDD.md` | Proposta | Remove a linha da outbox ao ir para a DLQ (destino da linha não decidido na reunião) | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-05 | `docs/FDD.md` | Decisão | Replay: ADMIN via requireRole recoloca o evento na outbox como PENDING e registra quem fez | TRANSCRICAO | [09:36] Larissa |

### docs/FDD.md, Contratos públicos

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | POST /api/v1/customers/:customerId/webhooks cadastra url e statuses e devolve a secret gerada (caminho é proposta) | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | GET /api/v1/customers/:customerId/webhooks lista os webhooks do customer, paginado, sem secret (caminho é proposta) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | PATCH /api/v1/webhooks/:id edita url, statuses e active (caminho é proposta) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato | DELETE /api/v1/webhooks/:id remove o webhook, 204 (caminho e cascata são proposta) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | POST /api/v1/webhooks/:id/rotate-secret gera secret nova; a antiga vale 24 h (caminho e 409 são proposta) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | GET /api/v1/webhooks/:id/deliveries devolve as 100 tentativas mais recentes | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | POST /api/v1/admin/webhooks/dead-letter/:id/replay, só ADMIN, responde 202 (status e corpo são proposta) | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | POST à URL do cliente com X-Event-Id, X-Webhook-Id, X-Timestamp, X-Signature e payload snake_case | TRANSCRICAO | [09:44] Diego |

### docs/FDD.md, Matriz de erros

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| WEBHOOK_NOT_FOUND | `docs/FDD.md` | Erro | 404, webhook inexistente; classe nova WebhookNotFoundError estende AppError | TRANSCRICAO | [09:28] Bruno |
| WEBHOOK_INVALID_URL | `docs/FDD.md` | Erro | 400, URL sem https; regra https em schema Zod do módulo com .refine, o service chama safeParse e lança WebhookInvalidUrlError (caminho (b), proposta) | TRANSCRICAO | [09:28] Bruno |
| WEBHOOK_INVALID_URL | `docs/FDD.md` | Erro | Recusa de URL http continua sendo validação no schema Zod | TRANSCRICAO | [09:23] Sofia |
| WEBHOOK_DEAD_LETTER_NOT_FOUND | `docs/FDD.md` | Erro | 404, item da DLQ inexistente no replay (proposta) | TRANSCRICAO | [09:35] Diego |
| WEBHOOK_ALREADY_REPLAYED | `docs/FDD.md` | Proposta | 409, replay de item já reprocessado; bloqueio de replay duplo é proposta (a auditoria pedida não o exige) | TRANSCRICAO | [09:36] Sofia |
| WEBHOOK_INACTIVE | `docs/FDD.md` | Erro | 422 no replay e DLQ direto no worker para webhook removido ou desativado (proposta) | TRANSCRICAO | [09:21] Bruno |
| WEBHOOK_SECRET_ROTATION_IN_PROGRESS | `docs/FDD.md` | Erro | 409, rotação com a secret antiga ainda nas 24 h (proposta) | TRANSCRICAO | [09:21] Sofia |
| WEBHOOK_DELIVERY_TIMEOUT | `docs/FDD.md` | Erro | Worker: cliente não respondeu em 10 s; retentável | TRANSCRICAO | [09:42] Diego |
| WEBHOOK_DELIVERY_FAILED | `docs/FDD.md` | Erro | Worker: resposta fora de 2xx, inclusive 3xx; retentável (proposta) | TRANSCRICAO | [09:15] Diego |
| WEBHOOK_CONNECTION_ERROR | `docs/FDD.md` | Erro | Worker: DNS, conexão recusada ou falha de TLS; retentável (proposta) | TRANSCRICAO | [09:14] Larissa |
| WEBHOOK_PAYLOAD_TOO_LARGE | `docs/FDD.md` | Erro | Worker: corpo acima de 64 KB vai direto para a DLQ, sem HTTP e sem truncar | TRANSCRICAO | [09:24] Larissa |
| WEBHOOK_SECRET_REQUIRED | `docs/FDD.md` | Erro | Worker: registro sem secret vai direto para a DLQ; invariante defensiva (proposta) | TRANSCRICAO | [09:28] Bruno |
| WEBHOOK_RETRIES_EXHAUSTED | `docs/FDD.md` | Erro | Worker: envio inicial + 5 retentativas falharam; DLQ com o último código | TRANSCRICAO | [09:15] Diego |

### docs/FDD.md, Estratégias de resiliência

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-RES-01 | `docs/FDD.md` | Decisão | Timeout HTTP de 10 s com AbortSignal.timeout; estourou é falha com retry | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | `docs/FDD.md` | Decisão (leitura adotada, RFC-QA-06) | 5 retentativas após o envio inicial, contador attempts na outbox | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | `docs/FDD.md` | Decisão | Backoff 1 min, 5 min, 30 min, 2 h, 12 h (quase 15 h no total) | TRANSCRICAO | [09:17] Diego |
| FDD-RES-04 | `docs/FDD.md` | Decisão | DLQ em tabela webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-RES-05 | `docs/FDD.md` | Decisão | Replay manual só por ADMIN, com auditoria de quem fez | TRANSCRICAO | [09:36] Sofia |
| FDD-RES-06 | `docs/FDD.md` | Requisito Não Funcional | Erro não retentável vai direto à DLQ: payload acima de 64 KB | TRANSCRICAO | [09:24] Larissa |
| FDD-RES-06 | `docs/FDD.md` | Proposta | Registro sem secret e webhook inativo também vão direto à DLQ, sem HTTP | TRANSCRICAO | [09:28] Bruno |
| FDD-RES-07 | `docs/FDD.md` | Proposta | Na partida do worker, linhas PROCESSING voltam a PENDING; reenvio coberto pelo at-least-once | TRANSCRICAO | [09:24] Diego |
| FDD-RES-08 | `docs/FDD.md` | Proposta | Queda do banco: o ciclo loga webhook_poll_failed e tenta de novo no próximo; processo não cai (necessidade: worker separado que não pode parar) | TRANSCRICAO | [09:11] Diego |
| FDD-RES-09 | `docs/FDD.md` | Decisão | Queda da API não para o worker, que é processo separado | TRANSCRICAO | [09:11] Diego |
| FDD-RES-10 | `docs/FDD.md` | Decisão | Duplicidade tratada pelo cliente com dedup por X-Event-Id | TRANSCRICAO | [09:26] Larissa |

### docs/FDD.md, Observabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-OBS-01 | `docs/FDD.md` | Métrica | Latência da mudança ao início do primeiro envio (startedAt da tentativa 1 menos createdAt da outbox), meta abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-02 | `docs/FDD.md` | Métrica | Eventos pendentes e idade do mais antigo PENDING, saúde do worker único | TRANSCRICAO | [09:12] Diego |
| FDD-OBS-03 | `docs/FDD.md` | Métrica | Tamanho da DLQ não reprocessada por motivo, base para decidir sobre e-mail | TRANSCRICAO | [09:37] Larissa |
| FDD-OBS-04 | `docs/FDD.md` | Métrica | Taxa de sucesso e falha por webhook e por dia | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-05 | `docs/FDD.md` | Métrica | Tempo de resposta do cliente: média e máximo de durationMs por webhook | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-06 | `docs/FDD.md` | Métrica | Envios por customer por minuto, insumo para decidir rate limiting | TRANSCRICAO | [09:39] Diego |
| FDD-OBS-07 | `docs/FDD.md` | Requisito Não Funcional | Logs worker_started e worker_stopped no molde do entry-point da API | CODIGO | src/server.ts |
| FDD-OBS-08 | `docs/FDD.md` | Proposta | Log webhook_orphans_recovered ao recuperar linhas PROCESSING do worker único | TRANSCRICAO | [09:12] Diego |
| FDD-OBS-09 | `docs/FDD.md` | Requisito Não Funcional | Log webhook_delivery_succeeded com status, durationMs e latencyMs | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-10 | `docs/FDD.md` | Requisito Não Funcional | Log webhook_delivery_failed com errorCode e nextAttemptAt | TRANSCRICAO | [09:15] Diego |
| FDD-OBS-11 | `docs/FDD.md` | Requisito Não Funcional | Log webhook_moved_to_dead_letter com failureReason e attempts | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-12 | `docs/FDD.md` | Proposta | Log webhook_poll_failed quando o ciclo do worker falha (resiliência de FDD-RES-08) | TRANSCRICAO | [09:11] Diego |
| FDD-OBS-13 | `docs/FDD.md` | Proposta | Logs webhook_created, webhook_updated e webhook_deleted com userId enquanto o CRUD é aberto | TRANSCRICAO | [09:37] Sofia |
| FDD-OBS-14 | `docs/FDD.md` | Proposta | Log webhook_secret_rotated com userId e previousSecretExpiresAt | TRANSCRICAO | [09:21] Sofia |
| FDD-OBS-15 | `docs/FDD.md` | Requisito Não Funcional | Log webhook_dead_letter_replayed com o usuário, para auditoria do replay | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-16 | `docs/FDD.md` | Requisito Não Funcional | Correlação sem tracing: X-Request-Id, orderId, eventId e headers X-Event-Id e X-Webhook-Id | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-16 | `docs/FDD.md` | Requisito Não Funcional | X-Webhook-Id no envio permite ao cliente citar o cadastro que caiu | TRANSCRICAO | [09:44] Sofia |

### docs/FDD.md, Integração com o sistema existente

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-INT-01 | `docs/FDD.md` | Integração | changeStatus chama publishWebhookEvent com o mesmo tx, logo após orderStatusHistory.create | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-01 | `docs/FDD.md` | Integração | Função publishWebhookEvent(tx, order, fromStatus, toStatus) chamada pelo order.service | TRANSCRICAO | [09:41] Bruno |
| FDD-INT-02 | `docs/FDD.md` | Integração | Só transições válidas chegam à função; statuses aceita os destinos e recusa PENDING | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | `docs/FDD.md` | Integração | Classes novas WebhookNotFoundError, WebhookDeadLetterNotFoundError e WebhookInvalidUrlError | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INT-03 | `docs/FDD.md` | Integração | Erros do módulo seguem AppError com códigos WEBHOOK_* | TRANSCRICAO | [09:28] Bruno |
| FDD-INT-04 | `docs/FDD.md` | Integração | Middleware de erro serializa os WEBHOOK_* da API sem mudança | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-04 | `docs/FDD.md` | Integração | Middleware de erro centralizado pega os erros novos sem mudar nada | TRANSCRICAO | [09:29] Bruno |
| FDD-INT-05 | `docs/FDD.md` | Integração | Schemas Zod do módulo no molde de validate; regra https em schema Zod do módulo aplicado pelo service com safeParse | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-05 | `docs/FDD.md` | Integração | Reuso do padrão de schemas Zod | TRANSCRICAO | [09:30] Larissa |
| FDD-INT-06 | `docs/FDD.md` | Integração | CRUD com authenticate; router admin com authenticate e requireRole(ADMIN) | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-06 | `docs/FDD.md` | Integração | Replay exige role ADMIN reaproveitando o requireRole existente | TRANSCRICAO | [09:36] Larissa |
| FDD-INT-06 | `docs/FDD.md` | Proposta | JWT não tem customer; customerId no path é proposta, ligada a RFC-QA-05 | TRANSCRICAO | [09:32] Larissa |
| FDD-INT-07 | `docs/FDD.md` | Integração | Mesmo logger Pino na API e no worker; redactPaths ampliado é proposta | CODIGO | src/shared/logger/index.ts |
| FDD-INT-07 | `docs/FDD.md` | Integração | Logger Pino do projeto, nada novo | TRANSCRICAO | [09:29] Bruno |
| FDD-INT-08 | `docs/FDD.md` | Integração | Novo entry-point do worker no molde de server.ts, sem buildApp e listen, com SIGINT/SIGTERM e prisma.$disconnect() | CODIGO | src/server.ts |
| FDD-INT-08 | `docs/FDD.md` | Integração | Scripts dev (tsx watch) e start (node dist) existentes servem de molde aos scripts do worker | CODIGO | package.json |
| FDD-INT-08 | `docs/FDD.md` | Integração | Novo entry-point worker.ts (a criar, ao lado de src/server.ts) e script npm run worker | TRANSCRICAO | [09:11] Larissa |
| FDD-INT-08 | `docs/FDD.md` | Proposta | Scripts propostos: worker (node --env-file=.env dist/worker.js) e worker:dev (tsx watch apontando para worker.ts) | TRANSCRICAO | [09:11] Larissa |
| FDD-INT-09 | `docs/FDD.md` | Integração | database.ts exporta createPrismaClient() e o singleton prisma que server.ts usa; env.ts exige as mesmas variáveis nos dois processos | CODIGO | src/config/database.ts |
| FDD-INT-09 | `docs/FDD.md` | Integração | PrismaClient separado por processo, mesmo banco e mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| FDD-INT-09 | `docs/FDD.md` | Proposta | Worker importa o singleton prisma, já instância própria por ser outro processo; não chama createPrismaClient() de novo | TRANSCRICAO | [09:30] Bruno |
| FDD-INT-10 | `docs/FDD.md` | Integração | buildControllers e buildApiRouter ganham o controller e os três routers de webhooks | CODIGO | src/app.ts |
| FDD-INT-10 | `docs/FDD.md` | Integração | Webhook como módulo igual aos outros em src/modules | TRANSCRICAO | [09:27] Bruno |
| FDD-INT-11 | `docs/FDD.md` | Integração | Schema ganha enum WebhookOutboxStatus, 4 modelos e relação em Customer; nova migration | CODIGO | prisma/schema.prisma |
| FDD-INT-11 | `docs/FDD.md` | Integração | IDs UUID seguindo o padrão do resto do projeto | TRANSCRICAO | [09:51] Larissa |
| FDD-INT-12 | `docs/FDD.md` | Integração | setup.ts limpa as tabelas novas; testes de atomicidade e replay no padrão de orders.test.ts | CODIGO | tests/setup.ts |
| FDD-INT-12 | `docs/FDD.md` | Integração | Integração no order.service e testes ponta a ponta na estimativa | TRANSCRICAO | [09:46] Larissa |

### docs/FDD.md, Arquivos a criar

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-NOVO-01 | `docs/FDD.md` | Integração | worker.ts em src/, entry-point do worker | TRANSCRICAO | [09:11] Larissa |
| FDD-NOVO-02 | `docs/FDD.md` | Integração | Pasta webhooks em src/modules/, módulo novo | TRANSCRICAO | [09:27] Bruno |
| FDD-NOVO-03 | `docs/FDD.md` | Integração | webhook.routes.ts com três routers: por customer, por id e admin | TRANSCRICAO | [09:27] Bruno |
| FDD-NOVO-04 | `docs/FDD.md` | Integração | webhook.controller.ts com os handlers dos contratos 01 a 07 | TRANSCRICAO | [09:27] Bruno |
| FDD-NOVO-05 | `docs/FDD.md` | Integração | webhook.service.ts com regras de cadastro, https, rotação, deliveries e replay | TRANSCRICAO | [09:27] Bruno |
| FDD-NOVO-06 | `docs/FDD.md` | Integração | webhook.repository.ts com acesso Prisma às 4 tabelas | TRANSCRICAO | [09:27] Bruno |
| FDD-NOVO-07 | `docs/FDD.md` | Integração | webhook.schemas.ts com os schemas Zod, inclusive o da URL com .refine de https | TRANSCRICAO | [09:27] Bruno |
| FDD-NOVO-08 | `docs/FDD.md` | Proposta | webhook.worker.ts com polling, envio, retry e DLQ; nome escolhido entre os dois sugeridos | TRANSCRICAO | [09:28] Bruno |
| FDD-NOVO-09 | `docs/FDD.md` | Proposta | webhook.publisher.ts com publishWebhookEvent (nome do arquivo é proposta) | TRANSCRICAO | [09:41] Bruno |
| FDD-NOVO-10 | `docs/FDD.md` | Proposta | webhook.signature.ts com geração de secret e HMAC via node:crypto | TRANSCRICAO | [09:22] Sofia |
| FDD-NOVO-11 | `docs/FDD.md` | Integração | Nova migration em prisma/migrations/ com as tabelas novas | TRANSCRICAO | [09:06] Diego |
| FDD-NOVO-12 | `docs/FDD.md` | Integração | Novo arquivo de teste webhooks.test.ts (a criar em tests/): CRUD, rotação, deliveries, replay | TRANSCRICAO | [09:46] Larissa |
| FDD-NOVO-13 | `docs/FDD.md` | Integração | Novo arquivo de teste webhook-worker.test.ts (a criar em tests/): envio, assinatura, timeout, backoff, DLQ, atomicidade | TRANSCRICAO | [09:46] Larissa |

### docs/FDD.md, Modelo de dados

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-DADOS-01 | `docs/FDD.md` | Proposta | Enum WebhookOutboxStatus: PENDING, PROCESSING, FAILED, DELIVERED | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-02 | `docs/FDD.md` | Proposta | Modelo Webhook (webhooks): url, statuses, secret, previousSecret, active, customerId | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-03 | `docs/FDD.md` | Proposta | Modelo WebhookOutbox (webhook_outbox): eventId, payload MediumText, status, attempts, nextAttemptAt, índice status e createdAt | TRANSCRICAO | [09:06] Diego |
| FDD-DADOS-04 | `docs/FDD.md` | Proposta | Modelo WebhookDeadLetter (webhook_dead_letter): payload, failureReason, attempts, failedAt, replayedById, sem FK | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-05 | `docs/FDD.md` | Proposta | Modelo WebhookDelivery (webhook_deliveries): attempt, success, responseStatus, requestPayload, responseBody, startedAt, durationMs | TRANSCRICAO | [09:34] Marcos |

### docs/FDD.md, Dependências e compatibilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-DEP-01 | `docs/FDD.md` | Dependência | fetch e AbortSignal.timeout nativos do Node 20 (engines.node >= 20); nenhuma lib nova é proposta | CODIGO | package.json |
| FDD-DEP-02 | `docs/FDD.md` | Dependência | node:crypto (createHmac, randomBytes) para HMAC-SHA256 e secret | TRANSCRICAO | [09:20] Sofia |
| FDD-DEP-03 | `docs/FDD.md` | Dependência | uuid 11.0.3 para o event_id, já usado no request-logger | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-DEP-03 | `docs/FDD.md` | Dependência | UUID gerado quando o evento entra na outbox | TRANSCRICAO | [09:25] Diego |
| FDD-DEP-04 | `docs/FDD.md` | Dependência | zod 3.23.8 para validação, já no projeto | CODIGO | package.json |
| FDD-DEP-04 | `docs/FDD.md` | Dependência | Validação no schema Zod | TRANSCRICAO | [09:23] Sofia |
| FDD-DEP-05 | `docs/FDD.md` | Dependência | pino 9.5.0 para logs, já no projeto | CODIGO | package.json |
| FDD-DEP-05 | `docs/FDD.md` | Dependência | Logger Pino já no projeto inteiro, nada novo | TRANSCRICAO | [09:29] Bruno |
| FDD-DEP-06 | `docs/FDD.md` | Dependência | MySQL 8.0 do docker-compose e Prisma 5.22.0 já no projeto | CODIGO | docker-compose.yml |
| FDD-DEP-06 | `docs/FDD.md` | Dependência | Outbox no MySQL existente, sem infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| FDD-DEP-07 | `docs/FDD.md` | Dependência | vitest 2.1.4 e supertest 7.0.0 com fileParallelism false | CODIGO | vitest.config.ts |
| FDD-DEP-07 | `docs/FDD.md` | Dependência | Testes ponta a ponta previstos na estimativa | TRANSCRICAO | [09:46] Larissa |
| FDD-DEP-08 | `docs/FDD.md` | Dependência | Revisão de segurança da Sofia, 2 dias úteis antes do deploy, sobre HMAC e geração de secret | TRANSCRICAO | [09:46] Sofia |
| FDD-DEP-09 | `docs/FDD.md` | Dependência | Documentação de integração e dedup no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| FDD-DEP-10 | `docs/FDD.md` | Dependência | Worker precisa rodar em cada ambiente; supervisão do processo não discutida | TRANSCRICAO | [09:11] Diego |

### docs/FDD.md, Critérios de aceite técnicos

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-CA-01 | `docs/FDD.md` | Critério de aceite | changeStatus com webhook interessado grava 1 linha PENDING por webhook na mesma transação | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-02 | `docs/FDD.md` | Critério de aceite | Falha ao gravar na outbox desfaz status e histórico | TRANSCRICAO | [09:41] Diego |
| FDD-CA-03 | `docs/FDD.md` | Critério de aceite | Sem webhook interessado no toStatus, nenhuma linha é inserida | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-04 | `docs/FDD.md` | Critério de aceite | Payload com os campos de FDD-CONTRATO-08, imutável se o pedido mudar depois (snapshot) | TRANSCRICAO | [09:52] Larissa |
| FDD-CA-05 | `docs/FDD.md` | Critério de aceite | Worker envia em menos de 10 s após o commit, com polling de 2 s; medido do createdAt da outbox até o startedAt da tentativa 1 | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-06 | `docs/FDD.md` | Critério de aceite | X-Signature é HMAC-SHA256 hex do corpo com a secret; os 5 headers presentes | TRANSCRICAO | [09:22] Sofia |
| FDD-CA-07 | `docs/FDD.md` | Critério de aceite | Resposta após 10 s conta como falha e agenda retentativa para +1 min | TRANSCRICAO | [09:42] Diego |
| FDD-CA-08 | `docs/FDD.md` | Critério de aceite | Sequência 1m/5m/30m/2h/12h e DLQ após envio inicial + 5 retentativas | TRANSCRICAO | [09:17] Larissa |
| FDD-CA-09 | `docs/FDD.md` | Critério de aceite | Corpo acima de 64 KB vai para a DLQ sem chamada HTTP | TRANSCRICAO | [09:24] Larissa |
| FDD-CA-10 | `docs/FDD.md` | Critério de aceite | Replay por ADMIN responde 202 com o mesmo eventId e grava replayedById; OPERATOR recebe 403 (condicional) | TRANSCRICAO | [09:36] Larissa |
| FDD-CA-11 | `docs/FDD.md` | Critério de aceite | URL http recusada com 400 WEBHOOK_INVALID_URL (schema Zod do módulo via safeParse no service); malformada com 400 VALIDATION_ERROR (condicional à proposta (b)) | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-12 | `docs/FDD.md` | Critério de aceite | Secret só nas respostas de 01 e 05; ausente em 02, 03 e nos logs | TRANSCRICAO | [09:31] Marcos |
| FDD-CA-13 | `docs/FDD.md` | Critério de aceite | Assinatura durante as 24 h da rotação conforme a opção que RFC-QA-07 fechar (condicional) | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-14 | `docs/FDD.md` | Critério de aceite | Deliveries devolve no máximo 100 itens, do mais novo ao mais antigo | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-15 | `docs/FDD.md` | Critério de aceite | Worker reiniciado devolve linhas PROCESSING para PENDING e as entrega (condicional) | TRANSCRICAO | [09:24] Diego |
| FDD-CA-16 | `docs/FDD.md` | Critério de aceite | Erros WEBHOOK_* da API saem no formato error.code, message, details do middleware | TRANSCRICAO | [09:29] Bruno |
| FDD-CA-17 | `docs/FDD.md` | Critério de aceite | Nenhuma dependência nova no package.json (proposta derivada de reuso máximo) | TRANSCRICAO | [09:30] Larissa |
| FDD-CA-18 | `docs/FDD.md` | Critério de aceite | Revisão de segurança concluída antes do deploy | TRANSCRICAO | [09:46] Sofia |

### docs/FDD.md, Riscos e mitigação

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-RISK-01 | `docs/FDD.md` | Risco | Falha na outbox bloqueia a mudança de status; aceito, pior seria status sem evento | TRANSCRICAO | [09:40] Bruno |
| FDD-RISK-02 | `docs/FDD.md` | Risco | Transação de changeStatus, já pesada, ganha leitura de webhooks e inserção | TRANSCRICAO | [09:04] Bruno |
| FDD-RISK-04 | `docs/FDD.md` | Risco | Evento posterior do mesmo pedido chega antes durante um retry | TRANSCRICAO | [09:12] Diego |
| FDD-RISK-05 | `docs/FDD.md` | Risco | Worker único limita a vazão; escala por partição fica para depois | TRANSCRICAO | [09:13] Diego |
| FDD-RISK-06 | `docs/FDD.md` | Risco | X-Timestamp fora da assinatura não impede replay de requisição capturada | TRANSCRICAO | [09:44] Diego |
| FDD-RISK-07 | `docs/FDD.md` | Risco | Vazamento de secret em log, nosso ou do cliente | TRANSCRICAO | [09:22] Diego |
| FDD-RISK-08 | `docs/FDD.md` | Risco | Secret guardada de forma recuperável no banco, exigida pelo HMAC com secret compartilhada | TRANSCRICAO | [09:20] Sofia |
| FDD-RISK-12 | `docs/FDD.md` | Risco | Tabelas crescem sem limite; arquivamento fora do escopo | TRANSCRICAO | [09:08] Diego |
| FDD-RISK-13 | `docs/FDD.md` | Risco | Worker parado sem ninguém perceber, por ser processo separado | TRANSCRICAO | [09:11] Diego |
| FDD-RISK-14 | `docs/FDD.md` | Risco | URL cadastrada para endereço interno (SSRF): lacuna levantada na redação, não discutida na reunião; vai para a revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| FDD-RISK-16 | `docs/FDD.md` | Risco | DELETE de webhook apaga em cascata linhas da outbox em processamento; worker falha ao gravar histórico e só loga webhook_poll_failed, sem DLQ (achado da redação) | TRANSCRICAO | [09:33] Bruno |
| FDD-RISK-16 | `docs/FDD.md` | Proposta | Mitigação alternativa: DELETE vira desativação lógica (active = false) e as pendentes vão para a DLQ com WEBHOOK_INACTIVE | TRANSCRICAO | [09:21] Bruno |

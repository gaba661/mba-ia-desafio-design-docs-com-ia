# Da Reunião ao Documento: Design Docs Gerados por IA

Entrega do desafio do módulo **Design Docs com IA** do MBA em Engenharia de Software com IA (Full Cycle). O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia#readme).

## Sobre o desafio

Uma empresa que opera um Order Management System (Node.js + TypeScript, Express, Prisma, MySQL) decidiu, numa reunião de cerca de 55 minutos entre tech lead, PM, dois engenheiros e a engenheira de segurança, construir um **Sistema de Webhooks de Notificação de Pedidos**: avisar clientes B2B em menos de 10 segundos quando o status de um pedido muda. Nada foi registrado além da transcrição da call ([`TRANSCRICAO.md`](TRANSCRICAO.md)).

A tarefa foi transformar essa transcrição, mais o código existente, num pacote de design docs acionável (PRD, RFC, FDD, 7 ADRs e um tracker de rastreabilidade) sem inventar nada: cada requisito, decisão e restrição precisa apontar para uma fala `[hh:mm] Nome` ou para um arquivo real do repositório. O código da aplicação não foi alterado; a entrega é só documentação.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| **Claude Code** (CLI) | Ambiente de trabalho: leitura do repositório e da transcrição, orquestração de subagentes, scripts de verificação, montagem do tracker e deste README. |
| **Claude Opus 5.5** | Sessão principal (orquestração) e subagentes de redação: um por documento (os 7 ADRs em 4 subagentes paralelos; RFC e FDD em paralelo; PRD), um corretor por rodada e três subagentes de varredura para o tracker. |
| **Claude Opus 5.5 como revisor adversarial** | Subagentes de contexto novo, que recebiam só o documento, a transcrição e o código (nunca o inventário nem o rascunho do autor) e tinham uma única missão: achar o que não tem origem. |
| **Claude Fable 5.2** | Planejamento antes de qualquer documento: leu o enunciado, o repositório, as transcrições do módulo, o plugin e os templates do professor e produziu o plano (inventário de 73 itens da reunião, 10 contradições internas, 14 lacunas, armadilhas e checklist). O plano ficou fora do repositório. |
| **Plugin do professor** ([claude-mkt-place](https://github.com/devfullcycle/claude-mkt-place), `adrs-management`) | `adr-analyzer`, `adr-generator` e `adr-linker` serviram de **base de prompt** (regras de MADR, `[NEEDS INPUT]` para lacunas, máximo de 3 opções, sem código no ADR, relações `dependsOn`/`relatesTo`). Não foram executados dentro do repo, porque gravam `mapping.md` e `potential-adrs/` em `docs/adrs/`. |
| **Templates e prompts do curso** (PRD de feature, FDD) | Esqueleto do PRD e do FDD, adaptados às seções obrigatórias do enunciado. O prompt de PRD do professor é uma entrevista: aqui a transcrição fez o papel do entrevistado. |
| **Script `verificar.sh`** (bash, gerado com a IA) | Checagem mecânica, repetida a cada rodada: títulos obrigatórios, todo caminho `src/`/`prisma/`/`tests/` citado existe, todo ID dos documentos está no tracker, formato e proporções do tracker, timestamps válidos e existentes, links relativos, tamanho do RFC, lista negra de itens descartados e código intocado. |

## Workflow adotado

1. **Planejamento e inventário.** Antes de escrever, a reunião foi classificada linha a linha em decisão, requisito funcional, requisito não funcional, restrição, descartado, adiado e detalhe secundário, cada item com `[hh:mm] Nome`. Isso incluiu as duas decisões tomadas depois que Marcos e Sofia saíram da call (UUID na outbox e snapshot do payload). Esse inventário virou a fonte única dos documentos e o esqueleto do tracker.
2. **ADRs primeiro.** Sete ADRs (as 6 decisões principais e mais 1 secundária), escritos por 4 subagentes em paralelo com o mesmo prompt (P2 abaixo). Os ADRs são donos do "porquê" e das alternativas.
3. **RFC e FDD em paralelo**, com uma lista de IDs compartilhada (`RFC-QA-NN`, `RFC-ALT-NN`, `FDD-CONTRATO-NN`) para os dois documentos se referenciarem sem depender um do outro.
4. **PRD por último**, como consolidação em linguagem de produto, com links para RFC, FDD e ADRs em vez de repetir conteúdo.
5. **Ciclo geração, revisão adversarial e correção** para cada documento (prompt P3 abaixo). Cada achado que procedia era registrado num log de iterações e aplicado por um subagente corretor com a lista exata de mudanças.
6. **Tracker por varredura.** Três subagentes leram os documentos prontos (PRD; RFC e ADRs; FDD) e geraram as linhas a partir dos IDs que aparecem nos documentos. Onde faltava ID, ele foi acrescentado no documento.
7. **Verificação mecânica e revisão final.** O `verificar.sh` rodou até ficar verde, e um último revisor conferiu o pacote inteiro contra os critérios de aceite, cruzando valores entre documentos e lendo por amostragem as falas citadas no tracker.

Regras que valeram para todos os documentos:
- **Um dono por fato.** O porquê fica no ADR, o "o que propomos" e as questões em aberto no RFC, o como no FDD, o por que e o quê no PRD. Os outros documentos fazem link.
- **Lacunas não são preenchidas por "boas práticas".** O que a reunião não decidiu vira questão em aberto no RFC (quando afeta cliente, segurança ou produto) ou proposta do FDD com o rótulo fixo *"Proposta deste FDD (não decidido na reunião)"*, sempre com a fala que criou a necessidade.
- **Arquivos que ainda não existem não são citados como caminho.** A reunião propõe um entry-point `worker.ts` e um módulo `webhooks`. Nos documentos eles aparecem como "novo `worker.ts`, a criar ao lado de `src/server.ts`" ou "novo módulo, a criar em `src/modules/`". Só caminhos que existem no repositório são escritos por inteiro.

## Prompts customizados

**1. ADR a partir da reunião** (adaptado do `adr-generator` do professor; usado nos 7 ADRs):

```text
Gere o(s) ADR(s) indicado(s) em português do Brasil, formato MADR enxuto, com exatamente estas seções,
nesta ordem: Status, Contexto, Direcionadores da decisão, Decisão, Alternativas Consideradas,
Consequências (Positivas / Negativas / Trade-off), Referências.

Regras:
- O ADR registra uma decisão já fechada na reunião. Status = Aceito.
- Alternativas Consideradas: só as ditas na reunião. Para cada uma: o que era, quem levantou [hh:mm] Nome,
  motivo do descarte com o argumento usado na call. Máximo 3.
- Consequências: toda negativa tem de existir de verdade (ex.: limitação aceita na reunião).
  Não inventar benefício.
- Sem bloco de código, sem endpoint, sem JSON, sem passo a passo (isso é do FDD).
- Só cite caminho de arquivo que exista no repositório (confira com test -e). Arquivo que ainda não existe
  é descrito em palavras, nunca como caminho src/...
- Todo fato com origem: [hh:mm] Nome copiado de uma linha real da TRANSCRICAO.md, ou caminho real.
  Se faltar informação, escreva "[LACUNA: o que falta]" em vez de inventar.
```

**2. Revisor adversarial** (usado em todas as rodadas de revisão, sempre num subagente de contexto novo):

```text
Você é revisor e não escreveu estes documentos. Sua tarefa é achar o que NÃO tem origem.
Entrada: <documentos>, TRANSCRICAO.md, código do repositório. Não leia o inventário nem o plano.

Para cada afirmação factual (número, nome, regra, decisão, requisito, caminho de arquivo, atribuição de fala):
1. Ache a linha "[hh:mm] Nome" ou o arquivo que a sustenta. Leia a linha; não confie na citação.
2. Classifique: OK | SEM ORIGEM | DISTORCIDA (diz mais que a fonte) | CONTRADIZ |
   DESCARTADO VIROU REQUISITO | FALA ERRADA (minuto ou pessoa).
3. Confira especialmente: e-mail de alerta, dashboard, rate limiting, exactly-once, ordenação global,
   Redis, customer_id vindo do JWT, arquivamento em 30 dias. Nenhum pode aparecer como requisito.
4. Confira os valores: 2 s, 10 s, <10 s, 64 KB, 5 tentativas, 1m/5m/30m/2h/12h, 24 h, últimos 100.
5. Todo caminho src/, prisma/ ou tests/ citado existe? Rode test -e.
6. Aponte parágrafo genérico (serviria para qualquer sistema de webhooks) e trecho duplicado entre documentos.
Saída: tabela só com o que NÃO está OK (trecho, classificação, fonte verificada, correção sugerida).
Não reescreva os documentos.
```

**3. Tracker por varredura** (trecho; usado pelos três subagentes do tracker):

```text
Monte docs/TRACKER.md varrendo os documentos prontos. Não invente itens: cada linha é um item que existe
num documento, com o mesmo ID que aparece nele.
- Fonte: exatamente TRANSCRICAO ou CODIGO.
- Localização: para TRANSCRICAO, exatamente "[hh:mm] Nome" (uma fala só, a que sustenta ou fecha o item;
  confira que a linha existe e diz o que o item diz). Para CODIGO, um caminho real (test -e).
- Proposta do FDD: Tipo "Proposta", Localização = fala que cria a necessidade. Nunca Tipo "Decisão".
- Arquivo novo (worker.ts, módulo webhooks): Fonte TRANSCRICAO, nunca CODIGO.
```

## Iterações e ajustes

Foram **4 ciclos principais**: geração dos ADRs e revisão; geração de RFC, FDD e PRD e revisão; tracker e verificação mecânica; revisão final de consistência. Somando as rodadas, os revisores adversariais apontaram 80 problemas (66 nas revisões por documento e 14 na revisão final), e todos foram corrigidos. Os mais representativos:

1. **Falas atribuídas à pessoa ou ao minuto errado.**
   - No ADR-004, "cliente com vários endpoints" estava atribuído a `[09:21] Bruno`; quem disse foi `[09:44] Sofia`.
   - No RFC, a DLQ em tabela separada estava atribuída a `[09:17] Larissa`, que só fez a pergunta; quem propôs foi `[09:18] Diego`.
   - O revisor achou 4 casos assim no RFC e outros nos ADRs. Depois disso, a regra "leia a linha, não confie na citação" passou a valer também para quem escreve.
2. **Contagem das tentativas.** "5 tentativas" com 5 intervalos (1 min, 5 min, 30 min, 2 h, 12 h) e "quase 15 horas entre primeira falha e última tentativa" só fecham como envio inicial mais 5 retentativas. A primeira versão do ADR-003 tratava isso como totalmente em aberto. O revisor mostrou que `[09:16] Diego` ("retentaria três vezes em 30 minutos", ou seja, 1 + 5 + 30 min) já apoia essa leitura. O RFC também marcava a dúvida como "adiada na reunião", mas a reunião nunca a levantou. Resultado: a leitura foi adotada e rotulada, e a confirmação formal ficou como questão em aberto levantada na redação (RFC-QA-06). PRD, RFC e FDD foram alinhados nas 4 passagens em que diziam só "5 tentativas".
3. **Contradição entre reunião e código.** Sofia diz que a recusa de URL http "é só uma validação no schema Zod" (`[09:23] Sofia`), e Bruno quer o código `WEBHOOK_INVALID_URL` (`[09:28] Bruno`). Só que no código todo erro de schema sai como `VALIDATION_ERROR` (`src/middlewares/validate.middleware.ts`), e o `NotFoundError` tem código fixo `NOT_FOUND` (`src/shared/errors/http-errors.ts`). A primeira versão do ADR-006 dizia que "a reunião aceitou" essas limitações, o que ninguém disse. A correção tratou o caso como achado do código, e o FDD passou a registrar a divergência com a fala da Sofia e a levá-la para a revisão de segurança.
4. **Invenção com cara de padrão de mercado.**
   - O FDD trazia um formato de `X-Signature` com duas assinaturas durante a rotação como contrato e critério de aceite, mas a reunião diz "X-Signature com o HMAC", no singular. Virou uma de duas opções dentro de uma questão em aberto (RFC-QA-07).
   - O FDD fechava o payload em "exatamente 9 campos", quando a fala foi "os campos básicos da order tipo total_cents", uma lista aberta.
   - "Nenhuma dependência nova" estava atribuída a uma fala sobre o logger.
5. **Altura errada e duplicação.**
   - O PRD trazia filtro na inserção, prefixo `WEBHOOK_` e worker separado como requisitos, que são decisões técnicas, e caminhos de teste.
   - O RFC tinha 6 questões de implementação numa tabela larga e uma coluna "Quem decide" sem origem.
   - Os três documentos foram enxugados para remeter ao dono de cada fato.
6. **Caminhos inexistentes no tracker.** O `verificar.sh` acusou quatro caminhos inexistentes nas linhas do tracker: o entry-point `worker.ts`, o módulo `webhooks` e dois arquivos de teste propostos, todos escritos com o caminho completo, como se já existissem. Foram reescritos como "a criar em `src/modules/`". O mesmo script tinha um bug: contava 410 linhas em vez de 411, porque o filtro de cabeçalho descartava `WEBHOOK_INVALID_URL` (INVALID contém "ID"). Foi corrigido.

7. **Revisão final de consistência.** O último revisor conferiu os critérios de aceite um a um e achou uma falha literal em "nenhuma decisão contradiz a transcrição". Para emitir `WEBHOOK_INVALID_URL`, o FDD tinha tirado a checagem de https do schema Zod e escrevia que isso "diverge explicitamente" da fala da Sofia. A solução concilia as duas falas: a regra https fica num schema Zod do módulo, que o service executa e cuja falha vira `WEBHOOK_INVALID_URL`. O mesmo revisor achou mais 13 problemas, entre eles:
   - a métrica de latência medida depois da resposta do cliente, o que somaria até 10 s à meta de menos de 10 s; passou a ser medida até o início do envio;
   - linhas do tracker cuja fala não sustentava o resumo, como versões de bibliotecas citadas como fala da reunião, que passaram a apontar para o `package.json`;
   - riscos e itens fora de escopo repetidos em três documentos, que passaram a ter um dono só;
   - o worker criando um segundo cliente Prisma além do singleton que já existe.

Também foram filtrados conscientemente:
- **Não viraram ADR:** https obrigatório e limite de 64 KB. A própria reunião disse que não são decisões arquiteturais (`[09:23] Sofia`, `[09:24] Larissa`), então ficaram como requisito não funcional e regra do FDD.
- **Ficaram fora de escopo, com a fala correspondente:** e-mail de aviso, painel visual, rate limiting, ordenação global, vários workers, arquivamento e exactly-once.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/PRD.md`](docs/PRD.md): problema, clientes, escopo, requisitos e métricas (por que e o quê).
2. [`docs/RFC.md`](docs/RFC.md): a proposta técnica em 3 páginas, as alternativas descartadas na reunião e as 13 questões em aberto.
3. [`docs/adrs/`](docs/adrs/README.md): as 7 decisões, uma por arquivo, com índice.
   - [ADR-001](docs/adrs/ADR-001-outbox-transacional-no-mysql.md) Outbox transacional no MySQL
   - [ADR-002](docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md) Worker em processo separado com polling
   - [ADR-003](docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) Retry com backoff exponencial e DLQ
   - [ADR-004](docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) Assinatura HMAC-SHA256 com secret por endpoint
   - [ADR-005](docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) Entrega at-least-once com X-Event-Id
   - [ADR-006](docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) Reuso dos padrões existentes do projeto
   - [ADR-007](docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) Snapshot do payload e filtro na inserção
4. [`docs/FDD.md`](docs/FDD.md): como construir. Fluxos, contratos HTTP, matriz de erros `WEBHOOK_*`, resiliência, observabilidade e a integração com o código existente.
5. [`docs/TRACKER.md`](docs/TRACKER.md): de onde veio cada item (411 linhas; 84% com fala da reunião, 63 com arquivo do código).

Convenções usadas em todos os documentos:
- `[hh:mm] Nome` é a fala da [`TRANSCRICAO.md`](TRANSCRICAO.md) que sustenta a afirmação.
- *"Proposta deste FDD (não decidido na reunião)"* marca o que o FDD precisou definir sem decisão da reunião.
- `RFC-QA-NN` aponta para uma questão em aberto do RFC.
- Arquivos citados com caminho completo existem no repositório. Os que a feature vai criar aparecem só pelo nome, com o diretório existente onde serão criados.

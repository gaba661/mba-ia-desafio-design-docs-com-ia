# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
|---|---|
| Autor | Gabriel Carlota |
| Status | Em revisão |
| Data | 2026-12-07 |
| Revisores | Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Segurança) |
| Origem | Reunião técnica de quinta-feira, [TRANSCRICAO.md](../TRANSCRICAO.md) |

## Resumo executivo (TL;DR)

- Propomos webhooks de saída a cada mudança de status de pedido, abaixo de 10 segundos (`[09:02] Marcos`).
- O evento nasce numa outbox no MySQL, na transação da mudança de status; um worker separado envia em polling de 2 segundos.
- Falha: envio inicial + 5 retentativas (leitura adotada, ver [RFC-QA-06](#questões-em-aberto)) com backoff 1m/5m/30m/2h/12h, depois DLQ com replay manual por ADMIN.
- Envio assinado com HMAC-SHA256 e secret por endpoint; entrega at-least-once, com `X-Event-Id` para deduplicar.
- Sem infraestrutura nova. Estimativa: 3 sprints, com a revisão de segurança incluída (`[09:47] Larissa`).

## Contexto e problema

- Atlas Comercial, MaxDistribuição e Nova Cargo querem saber quando o status dos pedidos muda; hoje consultam a API periodicamente, integração "lenta e cara" (`[09:00] Marcos`).
- A Atlas pode migrar para um concorrente se a entrega não sair até o fim do trimestre (`[09:00] Marcos`).
- "Tempo real" para eles é abaixo de 10 segundos, e o fluxo é só de saída (`[09:02] Marcos`, `[09:03] Sofia`).
- A mudança de status ocorre em `changeStatus` de `src/modules/orders/order.service.ts`, numa transação "já pesada" que não pode esperar HTTP de cliente nem ser desfeita porque o cliente caiu (`[09:04] Bruno`).
- Fora de escopo: e-mail ao cliente (`[09:37] Larissa`), painel visual (`[09:40] Larissa`), ordenação global (`[09:13] Larissa`), arquivamento das linhas entregues (`[09:08] Diego`).

## Proposta técnica

```mermaid
flowchart LR
  A[changeStatus] -->|mesma transação| O[(webhook_outbox)]
  W[Worker, polling 2 s] -->|lê pendentes| O
  W -->|HTTPS assinado| C[Cliente]
  W -->|tentativas esgotadas| D[(webhook_dead_letter)]
  D -->|replay ADMIN| O
```

**1. Outbox transacional.** O evento é gravado na `webhook_outbox` na transação que muda o status; se a inserção falhar, tudo dá rollback: "Não pode ter caso de status mudar e evento não sair" (`[09:40] Bruno`). Dono: [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md).

**2. Snapshot e filtro na inserção.** A linha guarda o payload já renderizado, fiel ao momento da mudança (`[09:52] Larissa`); sem webhook interessado no status, nem insere (`[09:34] Bruno`). Dono: [ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md).

**3. Worker separado.** Um único worker, fora do processo da API, lê os pendentes a cada 2 segundos (`[09:09] Diego`, `[09:11] Diego`), na ordem de criação na outbox (`[09:12] Diego`). Ordem só por pedido e com um worker (`[09:13] Larissa`). Dono: [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md).

**4. Retry e DLQ.** Sem resposta em 10 segundos é falha (`[09:42] Diego`). Envio inicial + 5 retentativas (leitura adotada, ver [RFC-QA-06](#questões-em-aberto)) em 1m/5m/30m/2h/12h (`[09:17] Diego`, `[09:17] Larissa`); depois, tabela própria (`[09:18] Diego`) com replay restrito a ADMIN e auditado (`[09:36] Sofia`). Dono: [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md).

**5. Segurança.** HMAC-SHA256 sobre o corpo, em `X-Signature`, secret única por endpoint, rotação com 24 h de convivência (`[09:22] Sofia`). O https é validado no cadastro, por schema Zod (`[09:23] Sofia`); o teto de 64 KB (`[09:24] Larissa`) é checado no worker, proposta do [FDD](FDD.md). Dono: [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md).

**6. At-least-once.** O cliente pode receber duplicatas e deduplica pelo `X-Event-Id`, gerado na entrada da outbox (`[09:24] Diego`, `[09:25] Diego`); o portal destaca isso (`[09:26] Marcos`). Dono: [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).

**7. Encaixe no código.** Módulo `webhooks` no padrão atual, erros `AppError` com prefixo `WEBHOOK_`, Pino, middleware de erro, `requireRole` no replay (`[09:36] Larissa`), UUID (`[09:30] Larissa`, `[09:51] Larissa`). Expõe cadastro e histórico dos últimos 100 envios (`[09:34] Marcos`). Dono: [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md).

Contratos, fluxos e erros ficam no [FDD](FDD.md).

## Alternativas consideradas

| ID | Alternativa | Quem levantou | Trade-off que levou ao descarte | Detalhe |
|---|---|---|---|---|
| RFC-ALT-01 | Envio síncrono no service de orders | `[09:03] Larissa` (pergunta), descarte em `[09:04] Bruno` | Entrega imediata, mas "qualquer cliente lento vai travar mudança de status pra outros pedidos", e cliente fora do ar exigiria desfazer a mudança | [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md) |
| RFC-ALT-02 | Redis Streams ou fila externa | `[09:07] Larissa`, descarte em `[09:07] Diego` | Broker dedicado, mas mais infra para time pequeno: "Subir Redis Cluster pra isso é overengineering" | [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md) |
| RFC-ALT-03 | Trigger do banco ou LISTEN/NOTIFY | `[09:09] Bruno`, descarte em `[09:09] Diego` | Mais reativo, mas MySQL não tem listener nativo e trigger não avisa processo externo; polling de 2 s já atende | [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| RFC-ALT-04 | Exactly-once | `[09:25] Diego`, ao descartar | Pouparia o cliente de deduplicar, mas "exigiria coordenação dos dois lados e fica muito mais complexo" | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| RFC-ALT-05 | Secret global da plataforma | `[09:21] Sofia`, ao descartar | Gestão mais simples, mas "se vaza uma, vaza tudo" | [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) |
| RFC-ALT-06 | 3 tentativas / retry indefinido | `[09:16] Bruno` (3), `[09:15] Diego` (indefinido, ao descartar) | Três "retentaria três vezes em 30 minutos e mataria"; já houve cliente com 2 h de manutenção (`[09:16] Diego`). Indefinido deixa evento "pendurado pra sempre" (`[09:15] Diego`) | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |

## Questões em aberto

### Levantadas na reunião

| ID | Pergunta | Origem | Situação | Impacto se ficar sem decisão |
|---|---|---|---|---|
| RFC-QA-01 | Limitar a taxa de envio por cliente? | `[09:38] Diego`, `[09:39] Diego`, `[09:39] Larissa` | adiada na reunião | Rajada de chamadas no cliente |
| RFC-QA-02 | Avisar o cliente (e-mail) quando o webhook falha repetidamente? | `[09:37] Marcos`, `[09:37] Larissa` | adiada na reunião | Cliente só descobre a falha pelo histórico |
| RFC-QA-03 | Escalar para vários workers: particionar por pedido ou lock pessimista? | `[09:13] Diego` | adiada na reunião | Vazão limitada a um worker |
| RFC-QA-04 | Endurecer as permissões do cadastro, hoje aberto a qualquer role autenticada? | `[09:37] Sofia` | adiada na reunião | Somado ao achado do código (sem vínculo usuário↔customer), qualquer usuário autenticado configura webhook de qualquer customer |
| RFC-QA-05 | O customer do webhook vem no body ou no path? | `[09:32] Larissa` | adiada na reunião | Contrato do cadastro indefinido |

### Levantadas na redação

Situação: lacuna levantada na redação.

- **RFC-QA-06** As 5 tentativas contam o envio inicial? (`[09:17] Diego`, `[09:48] Larissa`). Tratamento proposto no [FDD](FDD.md): envio inicial + 5 retentativas.
- **RFC-QA-07** Qual secret assina durante as 24 h de convivência da rotação? (`[09:21] Sofia`). O [FDD](FDD.md) descreve duas opções: as duas assinaturas no header ou só a antiga até o fim da janela.
- **RFC-QA-08** Outbox com uma linha por evento ou por webhook interessado? (`[09:25] Diego`). Tratamento proposto no [FDD](FDD.md): uma por webhook.
- **RFC-QA-09** O replay da DLQ preserva o `X-Event-Id` original? (`[09:18] Diego`). Tratamento proposto no [FDD](FDD.md): preserva.
- **RFC-QA-10** Uma retentativa segura os eventos seguintes do mesmo pedido? (`[09:12] Diego`). Tratamento proposto no [FDD](FDD.md): não segura.
- **RFC-QA-11** A criação de pedido (PENDING, sem `changeStatus`) gera evento? (`[09:40] Bruno`). Tratamento proposto no [FDD](FDD.md): não gera até decisão.
- **RFC-QA-12** O `X-Timestamp` entra na assinatura? (`[09:44] Diego`). Tratamento proposto no [FDD](FDD.md): fica fora.
- **RFC-QA-13** Como o ADMIN descobre o id do item da DLQ para o replay? (`[09:18] Diego`). Tratamento proposto no [FDD](FDD.md): consulta direta à tabela.

## Impacto e riscos

- **RFC-IMP-01 Clientes:** recebem cada mudança abaixo de 10 segundos (`[09:02] Marcos`), mas passam a validar a assinatura e deduplicar (`[09:20] Sofia`, `[09:25] Sofia`); queda acima de quase 15 h, aceita pelo PM (`[09:17] Marcos`), depende de replay por ADMIN (`[09:18] Diego`, `[09:36] Sofia`).
- **RFC-IMP-02 Time:** mais um processo por ambiente, com PrismaClient próprio (`[09:11] Diego`, `[09:30] Bruno`); 3 sprints com pelo menos 2 dias úteis de revisão de segurança antes do deploy (`[09:46] Larissa`, `[09:46] Sofia`).
- **RFC-IMP-03 Sistema:** a transação de `changeStatus` ganha uma escrita e é desfeita se a outbox falhar (`[09:40] Bruno`); o polling acrescenta até ~2 s, dentro da meta (`[09:10] Larissa`).

| ID | Risco | Origem | Mitigação |
|---|---|---|---|
| RFC-RISK-03 | Duplicatas em cliente que não deduplica | `[09:24] Diego`, `[09:25] Sofia` | `X-Event-Id` estável e destaque no portal (`[09:26] Marcos`) |
| RFC-RISK-04 | Falha na outbox desfaz a mudança de status, consequência aceita: "Se a outbox falhar de inserir, rollback" | `[09:40] Bruno` | Inserção enxuta na transação, por função que recebe o tx (`[09:41] Bruno`); teto de 64 KB checado no worker, não na transação (proposta do [FDD](FDD.md)) |
| RFC-RISK-05 | Ordem perdida ao escalar | `[09:12] Diego` | Um worker nesta fase; RFC-QA-03 |
| RFC-RISK-08 | Latência de até ~2 s a mais por evento, pelo polling | `[09:10] Larissa` | Aceita: fica dentro da meta de 10 s (`[09:09] Diego`) |
| RFC-RISK-09 | O worker abre um pool de conexões próprio no mesmo MySQL | `[09:29] Diego`, `[09:30] Bruno` | Não discutida; avaliar o total de conexões na revisão (hipótese do autor) |

Riscos de produto (prazo da Atlas, cadastro sem vínculo usuário↔customer, rajada sem limite de taxa): ver [PRD, Riscos e mitigação](PRD.md#riscos-e-mitigação); o achado do código sobre o vínculo segue em RFC-QA-04.

## Decisões relacionadas

- [ADR-001: Outbox transacional no MySQL](adrs/ADR-001-outbox-transacional-no-mysql.md)
- [ADR-002: Worker em processo separado com polling](adrs/ADR-002-worker-em-processo-separado-com-polling.md)
- [ADR-003: Retry com backoff exponencial e DLQ](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-004: HMAC-SHA256 com secret por endpoint](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: At-least-once com X-Event-Id](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões existentes](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
- [ADR-007: Snapshot do payload e filtro na inserção](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)

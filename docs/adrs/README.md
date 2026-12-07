# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) da feature **Sistema de Webhooks de Notificação de Pedidos**.
Cada decisão arquitetural fechada na reunião técnica ([`TRANSCRICAO.md`](../../TRANSCRICAO.md)) fica em um arquivo próprio, no formato MADR enxuto, nomeado como `ADR-NNN-titulo-em-kebab-case.md`.

## Índice

| ADR | Título | Status | Decisão principal coberta |
|---|---|---|---|
| [ADR-001](ADR-001-outbox-transacional-no-mysql.md) | Outbox transacional no MySQL | Aceito | Padrão Outbox no MySQL |
| [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md) | Worker em processo separado com polling | Aceito | Worker em processo separado em polling |
| [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial (envio inicial + 5 retentativas) e DLQ em tabela separada | Aceito | Política de retry com backoff e DLQ |
| [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) | Assinatura HMAC-SHA256 com secret por endpoint | Aceito | Autenticação HMAC-SHA256 com secret por endpoint |
| [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com X-Event-Id | Aceito | Garantia at-least-once com `X-Event-Id` |
| [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md) | Reuso dos padrões existentes do projeto | Aceito | Reuso dos padrões existentes do projeto |
| [ADR-007](ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) | Snapshot do payload e filtro de eventos na inserção da outbox | Aceito | Decisão secundária (tomada no fim da reunião) |

## Relações

- ADR-002, ADR-003, ADR-005 e ADR-007 dependem do ADR-001 (a outbox é a base de todos).
- ADR-003 depende do ADR-002 (o worker executa a política de retry).
- ADR-004 e ADR-005 se relacionam: os dois definem headers do envio (`X-Signature`, `X-Event-Id`).
- ADR-006 atravessa todos: define onde cada peça entra no código existente.

Visão de conjunto e alternativas: [RFC](../RFC.md). Como construir: [FDD](../FDD.md).

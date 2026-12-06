# RFC - Request for Comments

## Metadados

- **Autor:** equipe do OMS
- **Status:** Em revisão
- **Data:** 2026-12-06
- **Revisores:** Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro de Pedidos), Diego (Engenheiro de Plataforma), Sofia (Segurança)

## TL;DR

Adicionar ao OMS um módulo de webhooks outbound para notificar clientes quando o status de pedidos muda. A mudança de status continuará confirmada por uma transação MySQL/Prisma, mas a entrega HTTP será registrada na outbox da mesma transação e processada por um worker separado em polling.

O delivery será assinado com HMAC-SHA256, seguirá a política at-least-once com `X-Event-Id` e terá retries com backoff mais uma DLQ para falhas permanentes.

## Contexto e problema

Três clientes B2B consultam `GET /orders` periodicamente para descobrir mudanças de status. Marcos informou que cada integração deseja uma resposta abaixo de 10 segundos e que a ausência da notificação pode causar migração para concorrentes.

O método `changeStatus` já executa atualização do pedido, histórico e possível ajuste de estoque em uma transação. Uma chamada HTTP síncrona tornaria esses recursos dependentes da disponibilidade e velocidade do destino externo.

## Proposta técnica

1. Estender `changeStatus` para consultar os endpoints ativos do cliente associados ao novo status e inserir snapshots na outbox dentro da transação principal.
2. Executar `src/worker.ts` como processo separado. O worker fará polling a cada 2 segundos e processará lotes pequenos.
3. Assinar cada envio com uma secret por endpoint, HMAC-SHA256 sobre o payload bruto e headers de identificação.
4. Aplicar cinco tentativas com backoff, mover a falha final para uma DLQ e permitir replay administrativo.
5. Expor CRUD autenticado de endpoints, consulta de deliveries e replay protegido por role `ADMIN`.
6. Reutilizar os módulos, schemas Zod, AppError, Pino, middleware centralizado e `requireRole` da aplicação.

O detalhe dos campos, payloads, estados e códigos está no [FDD](./FDD.md).

## Alternativas consideradas

### HTTP síncrono dentro de `changeStatus`

Descartada. Chamadas externas na transação poderiam atrasar ou impedir mudanças de status e criariam rollback ou inconsistência por indisponibilidade do cliente.

### Redis Streams ou outra fila externa

Descartada nesta fase. O repositório já usa MySQL e a equipe considerou Redis Cluster infraestrutura desnecessária para o volume atual.

### Worker dentro da API

Descartada. Reiniciar a instância da API perderia o processamento e acoplaria entrega externa à disponibilidade da aplicação web.

### Retry indefinido

Descartado. Cinco tentativas cobrem melhor a indisponibilidade planejada sem manter eventos sem solução indefinidamente.

## Questões em aberto

1. **Rate limiting de saída:** será observado antes de decidir limites ou filas por destino.
2. **Escala do worker:** múltiplos workers podem quebrar a ordem atual por `order_id`; particionamento e lock pessimista ficaram para o futuro.
3. **Armazenamento de deliveries entregues:** a reunião não decidiu uma política além da referência aos últimos 100 registros.

Nenhum desses pontos deve ser tratado como requisito fechado nesta revisão.

## Impacto e riscos

- **Operacional:** nova entrada `npm run worker`, PrismaClient próprio e monitoramento da outbox/DLQ.
- **Segurança:** segredo por endpoint, HTTPS, HMAC, rotação em 24 horas e revisão de segurança antes do deploy.
- **Consistência:** at-least-once admite duplicidade e exige deduplicação no cliente.
- **Disponibilidade:** falhas de destino não dão rollback em pedidos, mas acumulam retries e DLQ.
- **Prazo:** três sprints, incluindo uma revisão de segurança de pelo menos dois dias úteis.

Mitigações: lotes pequenos, timeout de 10 segundos, índices em status/created_at, logs Pino e replay manual auditado.

## Decisões relacionadas

- [ADR-001 - Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 - Retry com Backoff e DLQ](./adrs/ADR-002-retry-backoff-dlq.md)
- [ADR-003 - HMAC-SHA256 com Secret por Endpoint](./adrs/ADR-003-hmac-sha256-secret-por-endpoint.md)
- [ADR-004 - Entrega At-Least-Once](./adrs/ADR-004-at-least-once-event-id.md)
- [ADR-005 - Worker Separado em Polling](./adrs/ADR-005-worker-separado-polling.md)
- [ADR-006 - Reuso dos Padrões Existentes](./adrs/ADR-006-reuso-padroes-projeto.md)

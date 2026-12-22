# RFC (Request for Comments)

## Metadados

- **Autor:** equipe do OMS (Order Management System)
- **Status:** Em revisão
- **Data:** 2026-12-06
- **Revisores:** Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro de Pedidos), Diego (Engenheiro de Plataforma), Sofia (Segurança)

## TL;DR (Too Long; Didn't Read)

Adicionar ao OMS (Order Management System) um módulo de webhooks outbound para notificar clientes quando o status de pedidos muda. A mudança de status continuará confirmada por uma transação MySQL/Prisma, mas a entrega HTTP (Hypertext Transfer Protocol) será registrada na outbox da mesma transação e processada por um worker separado em polling.

O delivery será assinado com HMAC-SHA256 (Hash-based Message Authentication Code with Secure Hash Algorithm 256-bit), seguirá a política at-least-once com `X-Event-Id` e terá retries com backoff mais uma DLQ (Dead Letter Queue) para falhas permanentes.

## Contexto e problema

Três clientes B2B (Business-to-Business) consultam `GET /orders` periodicamente para descobrir mudanças de status. Marcos informou que cada integração deseja uma resposta abaixo de 10 segundos e que a ausência da notificação pode causar migração para concorrentes.

O método `changeStatus` já executa atualização do pedido, histórico e possível ajuste de estoque em uma transação. Uma chamada HTTP (Hypertext Transfer Protocol) síncrona tornaria esses recursos dependentes da disponibilidade e velocidade do destino externo.

## Proposta técnica

1. Estender `changeStatus` para consultar os endpoints ativos do cliente associados ao novo status e inserir snapshots na outbox dentro da transação principal.
2. Criar `src/worker.ts` como novo entry point proposto, executado em processo separado. O worker fará polling a cada 2 segundos e processará lotes pequenos.
3. Assinar cada envio com uma secret por endpoint, HMAC-SHA256 (Hash-based Message Authentication Code with Secure Hash Algorithm 256-bit) sobre o payload bruto e headers de identificação.
4. Executar a tentativa inicial imediatamente e seguir com retries após `1m`, `5m`, `30m`, `2h` e `12h`. Se o retry após `12h` também falhar, mover o evento para uma DLQ (Dead Letter Queue) e permitir replay administrativo. A contagem total de tentativas permanece uma questão em aberto: confirmar se as cinco tentativas mencionadas na reunião incluem a inicial ou se significam cinco retries além dela.
5. Expor CRUD (Create, Read, Update, Delete) autenticado de endpoints, consulta de deliveries e replay protegido por role `ADMIN`.
6. Reutilizar os módulos, schemas Zod, AppError, Pino, middleware centralizado e `requireRole` da aplicação.

O detalhe dos campos, payloads, estados e códigos está no [FDD (Feature Design Document)](./FDD.md).

## Alternativas consideradas

### HTTP (Hypertext Transfer Protocol) síncrono dentro de `changeStatus`

Descartada. Chamadas externas na transação poderiam atrasar ou impedir mudanças de status e criariam rollback ou inconsistência por indisponibilidade do cliente.

### Redis Streams ou outra fila externa

Descartada nesta fase. O repositório já usa MySQL e a equipe considerou Redis Cluster infraestrutura desnecessária para o volume atual.

### Worker dentro da API (Application Programming Interface)

Descartada. Reiniciar a instância da API (Application Programming Interface) perderia o processamento e acoplaria entrega externa à disponibilidade da aplicação web.

### Retry indefinido

Descartado. A progressão finita acordada evita manter eventos sem solução indefinidamente.

## Questões em aberto

1. **Rate limiting de saída:** será observado antes de decidir limites ou filas por destino.
2. **Escala do worker:** múltiplos workers podem quebrar a ordem atual por `order_id`; particionamento e lock pessimista ficaram para o futuro.
3. **Retenção de deliveries:** a reunião mencionou arquivamento após aproximadamente 30 dias, mas deixou a política fora desta fase; é necessário definir retenção e arquivamento antes da implementação.
4. **Proteção da secret em repouso:** a secret precisa ser recuperável para assinar os deliveries, mas a reunião não definiu o mecanismo de cifragem e gestão da chave.
5. **Nova rotação durante o grace period:** a reunião não definiu se uma nova rotação pode ocorrer antes de expirar a secret anterior.
6. **Contagem das tentativas de retry:** confirmar se as cinco tentativas mencionadas na reunião incluem a tentativa inicial imediata ou se são cinco retries após ela. A progressão acordada é `1m`, `5m`, `30m`, `2h`, `12h`, com envio à DLQ (Dead Letter Queue) após falha do retry após `12h`.

Nenhum desses pontos deve ser tratado como requisito fechado nesta revisão.

## Impacto e riscos

- **Operacional:** nova entrada `npm run worker`, PrismaClient próprio e monitoramento da outbox/DLQ (Dead Letter Queue).
- **Segurança:** segredo por endpoint, HTTPS (Hypertext Transfer Protocol Secure), HMAC (Hash-based Message Authentication Code), rotação em 24 horas e revisão de segurança antes do deploy.
- **Consistência:** at-least-once admite duplicidade e exige deduplicação no cliente.
- **Disponibilidade:** falhas de destino não dão rollback em pedidos, mas acumulam retries e DLQ (Dead Letter Queue).
- **Prazo:** três sprints, incluindo uma revisão de segurança de pelo menos dois dias úteis.

Mitigações: lotes pequenos, timeout de 10 segundos, índices em status/created_at, logs Pino e replay manual auditado.

## Decisões relacionadas

- [ADR-001 - Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 - Retry com Backoff e DLQ (Dead Letter Queue)](./adrs/ADR-002-retry-backoff-dlq.md)
- [ADR-003 - HMAC-SHA256 (Hash-based Message Authentication Code with Secure Hash Algorithm 256-bit) com Secret por Endpoint](./adrs/ADR-003-hmac-sha256-secret-por-endpoint.md)
- [ADR-004 - Entrega At-Least-Once](./adrs/ADR-004-at-least-once-event-id.md)
- [ADR-005 - Worker Separado em Polling](./adrs/ADR-005-worker-separado-polling.md)
- [ADR-006 - Reuso dos Padrões Existentes](./adrs/ADR-006-reuso-padroes-projeto.md)

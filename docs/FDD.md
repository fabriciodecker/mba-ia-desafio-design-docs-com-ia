# FDD (Feature Design Document)

## Contexto e motivação técnica

Esta feature cria notificações outbound para mudanças de status de pedidos sem executar HTTP (Hypertext Transfer Protocol) dentro da transação principal. A alteração está ligada ao [método changeStatus](../src/modules/orders/order.service.ts#L126), que já atualiza pedido, histórico e estoque dentro de `Prisma.$transaction`.

## Objetivos técnicos

- Garantir atomicidade entre mudança de status e registro da outbox.
- Processar entregas em um worker separado.
- Preservar um snapshot estável do evento.
- Assinar e entregar payloads com identificadores e headers consistentes.
- Retentar falhas e registrar DLQ (Dead Letter Queue).
- Reutilizar autenticação, erros, logging e validação existentes.

## Escopo e exclusões

Incluem CRUD (Create, Read, Update, Delete) de endpoints, deliveries, replay administrativo, outbox, worker, retries e HMAC (Hash-based Message Authentication Code).

Ficam fora: dashboard visual, email, inbound webhooks, rate limiting de saída imediato e garantia de ordenação global.

## Modelo de dados proposto

O desenho em Prisma deve contemplar:

- `WebhookEndpoint`: `id`, `customerId`, `url`, `currentSecretCiphertext`, `previousSecretCiphertext?`, `previousSecretExpiresAt?`, `active`, `eventStatuses`, `createdAt`, `updatedAt`. A secret precisa ser recuperável para calcular HMAC; um hash não serve para assinar deliveries. O mecanismo e a chave de cifragem em repouso ainda precisam ser definidos.
- `WebhookOutbox`: `id` UUID (Universally Unique Identifier), `eventId` UUID (Universally Unique Identifier), `webhookId`, `customerId`, `payload` JSON (JavaScript Object Notation)/texto, `status`, `attemptCount`, `nextAttemptAt`, `lastError`, `createdAt`, `updatedAt`.
- `WebhookDelivery`: `id`, `outboxId`, `attempt`, `statusCode`, `response`, `error`, `responseTimeMs`, `deliveredAt`.
- `WebhookDeadLetter`: `id`, `outboxId`, `payload`, `failureReason`, `failedAt`.

Os estados da outbox são `PENDING`, `PROCESSING`, `DELIVERED` e `FAILED`.

## Fluxos detalhados

### 1. Criação do evento na outbox

1. `changeStatus` abre a transação existente.
2. Valida estado atual e transição.
3. Debita ou repõe estoque conforme `order.status.ts`.
4. Atualiza o pedido e cria o registro de histórico.
5. Lista endpoints ativos do customer cujo filtro contém o novo status.
6. Para cada endpoint elegível, renderiza o payload JSON (JavaScript Object Notation) snapshot.
7. Gera UUID (Universally Unique Identifier) da outbox e do `eventId`.
8. Insere na outbox antes do commit.

Se a outbox falhar, a transação faz rollback do pedido, histórico e estoque. Não existe status confirmado sem evento registrado quando há webhook elegível.

### 2. Processamento pelo worker

1. Polling a cada 2 segundos.
2. Buscar `PENDING` com `nextAttemptAt <= now`, mais antigo primeiro, em lote pequeno.
3. Marcar `PROCESSING`.
4. Construir request com payload armazenado.
5. Executar HTTP (Hypertext Transfer Protocol) com timeout de 10 segundos.
6. Em sucesso, marcar `DELIVERED` e registrar delivery.
7. Em falha, incrementar o contador e agendar os retries após `1m`, `5m`, `30m`, `2h` e `12h`, nessa ordem. Se o envio após o intervalo de `12h` falhar, mover para DLQ. O RFC registra como questão em aberto se a contagem de cinco tentativas inclui a inicial.

O worker será um novo entry point proposto em `src/worker.ts` (arquivo a criar), com instância Prisma própria. Não será executado dentro de `src/server.ts`.

### 3. Retry

A primeira tentativa ocorre imediatamente. Se falhar, executar retries após `1m`, `5m`, `30m`, `2h` e `12h`, respectivamente. A DLQ recebe o evento somente se também falhar o envio após o intervalo de `12h`. Isso corresponde a cinco retries além da tentativa inicial; o RFC mantém em aberto se a expressão “cinco tentativas” da reunião inclui ou não a inicial.

Cada falha registra status HTTP (Hypertext Transfer Protocol) ou erro de rede, tempo de resposta e motivo. A próxima execução só acontece depois de `nextAttemptAt`.

### 4. DLQ (Dead Letter Queue)

Após falha do retry executado depois do intervalo de `12h`, copiar payload e motivo para `WebhookDeadLetter` e marcar a entrada da outbox como removida da fila ativa.

### 5. Replay da DLQ (Dead Letter Queue)

`POST /admin/webhooks/dead-letter/:id/replay` exige role `ADMIN`.

1. Validar existência da DLQ (Dead Letter Queue).
2. Criar ou reativar entrada na outbox como `PENDING`.
3. Resetar tentativa para zero.
4. Registrar qual usuário realizou o replay.
5. Retornar `202 Accepted`.

## Payload

```json
{
  "event_id": "3c2b76f4-1ca1-4e3a-b4d5-7efec0edb4b1",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-20T14:32:10.000Z",
  "order_id": "0c13a6b1-bb7e-4fcd-8891-cb931ba7d82e",
  "order_number": "000001",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "e86e4a21-1e1e-47a1-a950-9d4d4ae0f45e",
  "total_cents": 14990
}
```

Não incluir itens do pedido no payload.

## Headers HTTP (Hypertext Transfer Protocol)

- `Content-Type: application/json`
- `X-Event-Id: <UUID>`
- `X-Signature: <HMAC-SHA256 calculado com a secret atual>`
- `X-Signature-Previous: <HMAC-SHA256 calculado com a secret anterior, somente durante as 24h de grace period>`
- `X-Timestamp: <timestamp ISO (International Organization for Standardization) 8601 do envio>`
- `X-Webhook-Id: <UUID do endpoint>`

Cada assinatura deve ser calculada sobre o corpo JSON (JavaScript Object Notation) exato enviado. Durante o grace period, o receptor pode validar a assinatura correspondente à secret nova ou à anterior; depois de 24 horas, `X-Signature-Previous` deixa de ser enviado.

## Contratos públicos

Todos os endpoints são prefixados por `/api/v1` e exigem Bearer JWT (JSON Web Token), exceto indicação contrária.

### POST /api/v1/webhooks

Request:

```json
{
  "customerId": "e86e4a21-1e1e-47a1-a950-9d4d4ae0f45e",
  "url": "https://cliente.example.com/oms/orders",
  "statuses": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created`:

```json
{
  "id": "d3a22e31-0ac7-46ec-bb8a-3ff8a4e13f6a",
  "customerId": "e86e4a21-1e1e-47a1-a950-9d4d4ae0f45e",
  "url": "https://cliente.example.com/oms/orders",
  "statuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "secret-retornada-apenas-na-criacao",
  "createdAt": "2026-11-20T14:30:00.000Z"
}
```

Status adicionais: `400`, `401`, `409`, `422`.

### GET /api/v1/webhooks?customerId=:customerId

Response `200 OK`:

```json
{
  "items": [
    {
      "id": "d3a22e31-0ac7-46ec-bb8a-3ff8a4e13f6a",
      "customerId": "e86e4a21-1e1e-47a1-a950-9d4d4ae0f45e",
      "url": "https://cliente.example.com/oms/orders",
      "statuses": ["SHIPPED", "DELIVERED"],
      "active": true
    }
  ],
  "total": 1
}
```

Status adicionais: `401`, `404`.

### PATCH /api/v1/webhooks/:id

Request:

```json
{
  "url": "https://cliente.example.com/v2/orders",
  "statuses": ["DELIVERED"],
  "active": true
}
```

Response `200 OK`:

```json
{
  "id": "d3a22e31-0ac7-46ec-bb8a-3ff8a4e13f6a",
  "url": "https://cliente.example.com/v2/orders",
  "statuses": ["DELIVERED"],
  "active": true,
  "updatedAt": "2026-11-20T14:35:00.000Z"
}
```

Status adicionais: `400`, `401`, `404`, `422`.

### DELETE /api/v1/webhooks/:id

Response `204 No Content`, sem corpo.

Status adicionais: `401`, `404`.

### POST /api/v1/webhooks/:id/rotate-secret

Request: sem corpo.

Response `200 OK`:

```json
{
  "id": "d3a22e31-0ac7-46ec-bb8a-3ff8a4e13f6a",
  "secret": "nova-secret-retornada-apenas-nesta-resposta",
  "previousSecretValidUntil": "2026-11-21T14:30:00.000Z"
}
```

A nova secret é exibida somente nesta resposta. A secret anterior permanece disponível ao worker para gerar `X-Signature-Previous` até `previousSecretValidUntil`. Status adicionais: `401`, `404`.

### GET /api/v1/webhooks/:id/deliveries

Response `200 OK`:

```json
{
  "items": [
    {
      "eventId": "3c2b76f4-1ca1-4e3a-b4d5-7efec0edb4b1",
      "status": "DELIVERED",
      "attempt": 1,
      "payload": {
        "event_id": "3c2b76f4-1ca1-4e3a-b4d5-7efec0edb4b1",
        "event_type": "order.status_changed"
      },
      "httpStatus": 200,
      "response": "accepted",
      "error": null,
      "responseTimeMs": 182,
      "deliveredAt": "2026-11-20T14:32:12.000Z"
    }
  ],
  "total": 1
}
```

O histórico retorna até os 100 deliveries mais recentes, incluindo payload enviado, resposta externa ou erro e tempo de resposta. Status adicionais: `401`, `404`.

### POST /api/v1/admin/webhooks/dead-letter/:id/replay

Response `202 Accepted`:

```json
{
  "deadLetterId": "8c83e0c8-75cb-48c1-9d8f-3fdf5c9fb70e",
  "outboxId": "a1bc9bb8-d10c-48d3-ae69-14e20f1bd9aa",
  "status": "PENDING",
  "replayedBy": "d8c2d75a-1f6c-4fc8-bf91-5f3a1d02b1a0"
}
```

Status adicionais: `401`, `403`, `404`.

## Matriz de erros previstos

| HTTP (Hypertext Transfer Protocol) | Código | Situação |
| --- | --- | --- |
| 400 | `WEBHOOK_INVALID_URL` | URL (Uniform Resource Locator) não é HTTPS (Hypertext Transfer Protocol Secure) ou não atende ao schema. |
| 400 | `WEBHOOK_PAYLOAD_TOO_LARGE` | Payload excede 64 KB (kilobytes). |
| 400 | `WEBHOOK_SECRET_REQUIRED` | Operação exige secret presente ou ativa. |
| 401 | `WEBHOOK_UNAUTHORIZED` | JWT (JSON Web Token) ausente ou inválido. |
| 403 | `WEBHOOK_FORBIDDEN` | Replay sem role `ADMIN`. |
| 404 | `WEBHOOK_NOT_FOUND` | Endpoint não encontrado. |
| 404 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | Item da DLQ (Dead Letter Queue) não encontrado. |
| 409 | `WEBHOOK_DUPLICATE_EVENT` | Evento já registrado ou replay duplicado. |
| 422 | `WEBHOOK_INACTIVE` | Endpoint inativo não pode ser enviado. |

Erros devem estender `AppError` para serem tratados pelo [error.middleware.ts](../src/middlewares/error.middleware.ts).

## Estratégias de resiliência

- HTTP (Hypertext Transfer Protocol) timeout: 10 segundos.
- Tentativa inicial imediata, seguida de retries após `1m`, `5m`, `30m`, `2h` e `12h`.
- Mover para DLQ (Dead Letter Queue) após falha do retry após `12h`; a contagem total de tentativas, incluindo ou não a inicial, está em aberto no RFC (Request for Comments).
- Lotear poucos eventos por execução.
- Polling de 2 segundos.
- DLQ (Dead Letter Queue) separada após falha permanente.
- Replay manual mantém `X-Event-Id` original.
- Rotação: secret antiga válida por 24 horas.

## Observabilidade

**Métricas sugeridas:**
- `webhook_outbox_pending_total`
- `webhook_outbox_processing_total`
- `webhook_dead_letter_total`
- `webhook_delivery_attempts_total{result}`
- `webhook_delivery_latency_seconds`
- `webhook_delivery_response_time_ms`

**Logs Pino:**
- Evento criado na outbox.
- Worker iniciou e terminou a execução.
- Tentativa entregue ou falha.
- Replay realizado, incluindo `actorId`, `deadLetterId` e `webhookId`.
- Nunca registrar secret ou headers de autorização completos.

**Tracing:**
Correlacionar pedido, evento, endpoint e delivery com `requestId`, `eventId`, `orderId` e `webhookId`. O tracing distribuído detalhado não é definido na reunião e deve preservar a identidade já acordada.

## Dependências e compatibilidade

- Node.js >=20 e TypeScript conforme `package.json`.
- Express, Prisma, Zod, Pino e JWT (JSON Web Token) existentes.
- MySQL como banco transacional e outbox.
- UUID (Universally Unique Identifier) seguindo o padrão já usado em `prisma/schema.prisma`.
- `@/api/v1` não é usado no projeto atual: os módulos usam `/api/v1` no app.

## Integração com o sistema existente

### src/modules/orders/order.service.ts

Adicionar `publishWebhookEvent(tx, order, fromStatus, toStatus)` após atualização e histórico dentro da transação existente de `changeStatus`.

### src/modules/orders/order.status.ts

Reutilizar `canTransition` e os estados para confirmar transições válidas antes da criação do evento.

### prisma/schema.prisma

Adicionar modelos da outbox, delivery, endpoint e DLQ (Dead Letter Queue), usando UUID (Universally Unique Identifier) e índices em status e timestamp.

### src/modules/orders/order.routes.ts

A criação de evento continua iniciada pela rota PATCH de status existente. Não deve haver endpoint público de reenvio síncrono no módulo de orders.

### src/modules/webhooks (novo módulo proposto)

Seguir o padrão dos módulos existentes, com controller, service, repository, routes e schemas.

### src/middlewares/auth.middleware.ts

Usar `authenticate` nos endpoints e `requireRole('ADMIN')` no replay.

### src/middlewares/error.middleware.ts

Estender `AppError` e reutilizar a serialização central.

### src/shared/logger/index.ts

Usar Pino com os campos de correlação e redaction existentes.

### src/routes/index.ts

Registrar os routers de webhook no router raiz da API (Application Programming Interface).

### src/worker.ts (novo arquivo proposto)

Criar entry-point separado, carregar o mesmo banco e instanciar PrismaClient próprio.

## Critérios de aceite técnicos

- Build e testes existentes continuam funcionando.
- A outbox é criada na mesma transação que o status.
- O worker é executado separadamente.
- Polling ocorre a cada 2 segundos.
- Cada payload tem menos de 64 KB (kilobytes).
- HMAC (Hash-based Message Authentication Code) usa secret do endpoint e corpo bruto.
- URL (Uniform Resource Locator) HTTP (Hypertext Transfer Protocol) é rejeitada.
- Os headers obrigatórios estão presentes.
- Retry usa a sequência fechada `1m`, `5m`, `30m`, `2h`, `12h`, e a DLQ (Dead Letter Queue) ocorre após falha do envio posterior ao intervalo de `12h`.
- A DLQ (Dead Letter Queue) preserva payload e motivo.
- Replay exige `ADMIN` e gera log de auditoria.
- Pino não registra secret.

## Riscos e mitigação

- **Duplicidade:** at-least-once e `X-Event-Id`.
- **Perda de evento:** outbox transacional.
- **Travamento do worker:** timeout de 10 segundos e lotes pequenos.
- **Secret vazada:** secreto por endpoint e rotação.
- **Backlog:** métricas e DLQ (Dead Letter Queue).
- **Ordem quebrada:** operar com único worker na fase inicial e revisar antes da escala.

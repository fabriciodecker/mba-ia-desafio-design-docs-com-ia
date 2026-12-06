# Tracker de Rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook com URL, secret e customer | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Filtrar eventos pelos status desejados | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Listar webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Editar configuração do webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Inserir evento na outbox na mudança de status | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Não criar outbox sem webhook interessado no status | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Salvar payload renderizado como snapshot | TRANSCRICAO | [09:51] Bruno |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Entregar payload JSON com headers definidos | TRANSCRICAO | [09:43] Diego |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Retentar até cinco vezes | TRANSCRICAO | [09:15] Diego |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Mover falhas permanentes para DLQ | TRANSCRICAO | [09:17] Diego |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Replay manual protegido por ADMIN | TRANSCRICAO | [09:18] Diego |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Consultar histórico de deliveries | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Rotação de secret com grace period de 24 horas | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-15 | docs/PRD.md | Requisito Funcional | Identificar evento por X-Event-Id UUID | TRANSCRICAO | [09:25] Diego |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | URL HTTPS obrigatória | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Limite de payload de 64 KB | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Timeout HTTP de 10 segundos | TRANSCRICAO | [09:42] Diego |
| PRD-MET-01 | docs/PRD.md | Objetivo Mensurável | Entrega abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-MET-02 | docs/PRD.md | Objetivo Mensurável | Polling a cada 2 segundos | TRANSCRICAO | [09:09] Diego |
| PRD-SCOPE-01 | docs/PRD.md | Restrição | Email fica fora desta fase | TRANSCRICAO | [09:37] Larissa |
| PRD-SCOPE-02 | docs/PRD.md | Restrição | Dashboard visual fora de escopo | TRANSCRICAO | [09:39] Larissa |
| PRD-SCOPE-03 | docs/PRD.md | Questão em Aberto | Rate limiting de saída será observado | TRANSCRICAO | [09:39] Diego |
| PRD-SCOPE-04 | docs/PRD.md | Restrição | Feature cobre apenas webhooks outbound | TRANSCRICAO | [09:02] Sofia |
| RFC-ALT-01 | docs/RFC.md | Alternativa | HTTP síncrono descartado | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa | Redis/infra adicional descartada | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa | Worker na API descartado | TRANSCRICAO | [09:11] Diego |
| RFC-OPEN-01 | docs/RFC.md | Questão em Aberto | Rate limiting de saída | TRANSCRICAO | [09:38] Diego |
| RFC-OPEN-02 | docs/RFC.md | Questão em Aberto | Escala com múltiplos workers | TRANSCRICAO | [09:13] Diego |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox no MySQL na mesma transação | TRANSCRICAO | [09:06] Diego |
| ADR-002 | docs/adrs/ADR-002-retry-backoff-dlq.md | Decisão | Cinco tentativas com backoff e DLQ separada | TRANSCRICAO | [09:17] Diego |
| ADR-003 | docs/adrs/ADR-003-hmac-sha256-secret-por-endpoint.md | Decisão | HMAC-SHA256 e secret por endpoint | TRANSCRICAO | [09:20] Sofia |
| ADR-004 | docs/adrs/ADR-004-at-least-once-event-id.md | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:24] Diego |
| ADR-005 | docs/adrs/ADR-005-worker-separado-polling.md | Decisão | Worker separado com polling de 2 segundos | TRANSCRICAO | [09:09] Diego |
| ADR-006 | docs/adrs/ADR-006-reuso-padroes-projeto.md | Decisão | Reuso dos padrões existentes | TRANSCRICAO | [09:30] Larissa |
| FDD-FLOW-01 | docs/FDD.md | Fluxo Técnico | Outbox inserida dentro da transação | TRANSCRICAO | [09:40] Bruno |
| FDD-FLOW-02 | docs/FDD.md | Fluxo Técnico | Payload renderizado no momento da mudança | TRANSCRICAO | [09:52] Diego |
| FDD-FLOW-03 | docs/FDD.md | Fluxo Técnico | Backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FDD-FLOW-04 | docs/FDD.md | Fluxo Técnico | Replay da DLQ com role ADMIN | TRANSCRICAO | [09:36] Larissa |
| FDD-PAYLOAD-01 | docs/FDD.md | Contrato | Campos básicos do payload JSON | TRANSCRICAO | [09:43] Diego |
| FDD-HEADERS-01 | docs/FDD.md | Contrato | Headers X-Event-Id, X-Signature, X-Timestamp e X-Webhook-Id | TRANSCRICAO | [09:44] Diego |
| FDD-ERROR-01 | docs/FDD.md | Matriz de Erros | Códigos no padrão WEBHOOK_* | TRANSCRICAO | [09:28] Bruno |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logger Pino existente | TRANSCRICAO | [09:29] Bruno |
| CODE-001 | docs/FDD.md | Código Existente | `changeStatus` usa transação Prisma | CODIGO | src/modules/orders/order.service.ts |
| CODE-002 | docs/FDD.md | Código Existente | Transições e regras de estoque estão em módulo separado | CODIGO | src/modules/orders/order.status.ts |
| CODE-003 | docs/FDD.md | Código Existente | UUIDs são usados como padrão das entidades | CODIGO | prisma/schema.prisma |
| CODE-004 | docs/FDD.md | Código Existente | `requireRole` implementa autorização por role | CODIGO | src/middlewares/auth.middleware.ts |
| CODE-005 | docs/FDD.md | Código Existente | Middleware centraliza serialização de erros | CODIGO | src/middlewares/error.middleware.ts |
| CODE-006 | docs/FDD.md | Código Existente | AppError contém status e código padronizado | CODIGO | src/shared/errors/app-error.ts |
| CODE-007 | docs/FDD.md | Código Existente | Pino já é usado com redaction | CODIGO | src/shared/logger/index.ts |
| CODE-008 | docs/FDD.md | Código Existente | API monta módulos em `/api/v1` | CODIGO | src/app.ts |
| CODE-009 | docs/FDD.md | Código Existente | Router central registra módulos | CODIGO | src/routes/index.ts |
| CODE-010 | docs/adrs/ADR-006-reuso-padroes-projeto.md | Código Existente | Rotas usam Zod e autenticação normal | CODIGO | src/modules/orders/order.routes.ts |

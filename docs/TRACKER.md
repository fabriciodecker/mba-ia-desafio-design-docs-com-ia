# Tracker de Rastreabilidade

| ID (Identifier) | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook com URL (Uniform Resource Locator), secret e customer | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Filtrar eventos pelos status desejados | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Listar webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Editar configuração do webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Inserir evento na outbox na mudança de status | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Não criar outbox sem webhook interessado no status | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Salvar payload renderizado como snapshot | TRANSCRICAO | [09:52] Larissa |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Entregar payload JSON (JavaScript Object Notation) com headers definidos | TRANSCRICAO | [09:43] Diego |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Retry após 1m/5m/30m/2h/12h; contagem total de tentativas em aberto no RFC | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Mover falhas permanentes para DLQ (Dead Letter Queue) | TRANSCRICAO | [09:17] Diego |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Replay manual protegido por ADMIN (Administrator) e auditado | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Consultar últimos 100 deliveries com resultado, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Solicitar rotação via API e manter a secret anterior por 24 horas | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-15 | docs/PRD.md | Requisito Funcional | Identificar evento por X-Event-Id UUID (Universally Unique Identifier) | TRANSCRICAO | [09:25] Diego |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | URL (Uniform Resource Locator) HTTPS (Hypertext Transfer Protocol Secure) obrigatória | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Limite de payload de 64 KB (kilobytes) | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Timeout HTTP (Hypertext Transfer Protocol) de 10 segundos | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Worker executado em processo separado da API (Application Programming Interface) | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Polling do worker a cada 2 segundos | TRANSCRICAO | [09:09] Diego |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Secret única por endpoint webhook | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Entrega at-least-once com deduplicação no receptor | TRANSCRICAO | [09:25] Diego; [09:26] Larissa |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Reutilizar Pino e evitar exposição de secrets nos logs | CODIGO | src/shared/logger/index.ts |
| PRD-MET-01 | docs/PRD.md | Objetivo Mensurável | Entrega abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-MET-02 | docs/PRD.md | Objetivo Mensurável | Polling a cada 2 segundos | TRANSCRICAO | [09:09] Diego |
| PRD-MET-03 | docs/PRD.md | Objetivo Mensurável | Timeout de resposta HTTP limitado a 10 segundos | TRANSCRICAO | [09:42] Diego |
| PRD-SCOPE-01 | docs/PRD.md | Restrição | Email fica fora desta fase | TRANSCRICAO | [09:37] Larissa |
| PRD-SCOPE-02 | docs/PRD.md | Restrição | Dashboard visual fora de escopo | TRANSCRICAO | [09:39] Larissa |
| PRD-SCOPE-03 | docs/PRD.md | Questão em Aberto | Rate limiting de saída será observado | TRANSCRICAO | [09:39] Diego |
| PRD-SCOPE-04 | docs/PRD.md | Restrição | Feature cobre apenas webhooks outbound | TRANSCRICAO | [09:02] Sofia |
| PRD-SCOPE-05 | docs/PRD.md | Restrição | Arquivamento automático ficou fora de escopo; foi citada retenção aproximada de 30 dias | TRANSCRICAO | [09:08] Diego |
| PRD-SCOPE-06 | docs/PRD.md | Restrição | Email como fallback fica para uma fase futura | TRANSCRICAO | [09:48] Larissa |
| PRD-SCOPE-07 | docs/PRD.md | Restrição | Dashboard visual fora de escopo | TRANSCRICAO | [09:40] Larissa |
| PRD-RISK-01 | docs/PRD.md | Risco | Indisponibilidade planejada do destino pode esgotar os retries | TRANSCRICAO | [09:16] Diego |
| PRD-RISK-02 | docs/PRD.md | Risco | Vazamento de secret exige isolamento por endpoint e rotação | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-03 | docs/PRD.md | Risco | Chamadas síncronas a destinos lentos podem bloquear mudanças de status | TRANSCRICAO | [09:04] Bruno |
| PRD-RISK-04 | docs/PRD.md | Risco | Retries podem duplicar uma entrega já aceita pelo destino | TRANSCRICAO | [09:24] Diego |
| PRD-RISK-05 | docs/PRD.md | Risco | Replay administrativo requer autorização e auditoria | TRANSCRICAO | [09:36] Sofia |
| PRD-DEC-01 | docs/PRD.md | Decisão | Usar outbox transacional no MySQL em vez de chamada síncrona | TRANSCRICAO | [09:06] Diego |
| PRD-DEC-02 | docs/PRD.md | Trade-off | Evitar Redis/fila externa para não adicionar infraestrutura nesta fase | TRANSCRICAO | [09:07] Diego |
| PRD-DEC-03 | docs/PRD.md | Decisão | Preferir at-least-once a exactly-once distribuído | TRANSCRICAO | [09:26] Larissa |
| PRD-DEC-04 | docs/PRD.md | Decisão | Persistir falhas permanentes em tabela DLQ separada | TRANSCRICAO | [09:18] Diego |
| PRD-DEC-05 | docs/PRD.md | Decisão | Usar secret exclusiva por endpoint em vez de secret global | TRANSCRICAO | [09:21] Sofia |
| PRD-AC-01 | docs/PRD.md | Critério de Aceitação | Indisponibilidade do destino não deve impedir mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-AC-02 | docs/PRD.md | Critério de Aceitação | Falha ao inserir outbox deve reverter a transação do pedido | TRANSCRICAO | [09:40] Bruno |
| PRD-AC-03 | docs/PRD.md | Critério de Aceitação | Entregar somente eventos dos status selecionados pelo endpoint | TRANSCRICAO | [09:33] Bruno |
| PRD-AC-04 | docs/PRD.md | Critério de Aceitação | Rejeitar URL não HTTPS (Hypertext Transfer Protocol Secure) | TRANSCRICAO | [09:23] Sofia |
| PRD-AC-05 | docs/PRD.md | Critério de Aceitação | Rejeitar payload acima de 64 KB (kilobytes) | TRANSCRICAO | [09:24] Larissa |
| PRD-AC-06 | docs/PRD.md | Critério de Aceitação | Manter X-Event-Id estável entre tentativas | TRANSCRICAO | [09:25] Diego |
| PRD-AC-07 | docs/PRD.md | Critério de Aceitação | Assinar o corpo do request com HMAC-SHA256 (Hash-based Message Authentication Code with Secure Hash Algorithm 256-bit) | TRANSCRICAO | [09:22] Sofia |
| PRD-AC-08 | docs/PRD.md | Critério de Aceitação | Mover para DLQ após esgotar tentativas e permitir replay administrativo | TRANSCRICAO | [09:17] Diego; [09:36] Sofia |
| PRD-AC-09 | docs/PRD.md | Critério de Aceitação | Expor histórico de até 100 deliveries com payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| RFC-ALT-01 | docs/RFC.md | Alternativa | HTTP (Hypertext Transfer Protocol) síncrono descartado | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa | Redis/infra adicional descartada | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa | Worker na API (Application Programming Interface) descartado | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa | Trigger não notifica processos externos; polling foi preferido | TRANSCRICAO | [09:09] Diego |
| RFC-OPEN-01 | docs/RFC.md | Questão em Aberto | Rate limiting de saída | TRANSCRICAO | [09:38] Diego |
| RFC-OPEN-02 | docs/RFC.md | Questão em Aberto | Escala com múltiplos workers | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-03 | docs/RFC.md | Questão em Aberto | Definir retenção e arquivamento; a reunião citou cerca de 30 dias sem fechar política | TRANSCRICAO | [09:08] Diego |
| RFC-OPEN-04 | docs/RFC.md | Questão em Aberto | Definir proteção e gestão da chave da secret armazenada | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia |
| RFC-OPEN-05 | docs/RFC.md | Questão em Aberto | Definir se uma nova rotação pode ocorrer durante o grace period | TRANSCRICAO | [09:21] Sofia |
| RFC-RISK-01 | docs/RFC.md | Risco | Entrega síncrona acoplaria pedidos à latência/indisponibilidade do cliente | TRANSCRICAO | [09:04] Bruno |
| RFC-RISK-02 | docs/RFC.md | Risco | Falhas de rede podem causar duplicidade; receptor deduplica por event ID | TRANSCRICAO | [09:24] Diego; [09:26] Larissa |
| RFC-RISK-03 | docs/RFC.md | Risco | Exposição de dados e secrets exige assinatura, HTTPS e isolamento por endpoint | TRANSCRICAO | [09:19] Sofia; [09:21] Sofia |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox no MySQL na mesma transação | TRANSCRICAO | [09:06] Diego |
| ADR-002 | docs/adrs/ADR-002-retry-backoff-dlq.md | Decisão | Backoff 1m/5m/30m/2h/12h e DLQ após falha do retry final; contagem de tentativas em aberto no RFC | TRANSCRICAO | [09:17] Diego |
| ADR-003 | docs/adrs/ADR-003-hmac-sha256-secret-por-endpoint.md | Decisão | HMAC-SHA256 (Hash-based Message Authentication Code with Secure Hash Algorithm 256-bit), secret por endpoint e dupla assinatura durante o grace period | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia |
| ADR-004 | docs/adrs/ADR-004-at-least-once-event-id.md | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:25] Diego |
| ADR-005 | docs/adrs/ADR-005-worker-separado-polling.md | Decisão | Worker separado com polling de 2 segundos | TRANSCRICAO | [09:09] Diego |
| ADR-006 | docs/adrs/ADR-006-reuso-padroes-projeto.md | Decisão | Reuso dos padrões existentes | TRANSCRICAO | [09:30] Larissa |
| FDD-FLOW-01 | docs/FDD.md | Fluxo Técnico | Outbox inserida dentro da transação | TRANSCRICAO | [09:40] Bruno |
| FDD-FLOW-02 | docs/FDD.md | Fluxo Técnico | Payload renderizado no momento da mudança | TRANSCRICAO | [09:52] Larissa |
| FDD-FLOW-03 | docs/FDD.md | Fluxo Técnico | Tentativa inicial e retries após 1m/5m/30m/2h/12h; DLQ após falha do retry após 12h | TRANSCRICAO | [09:17] Larissa |
| FDD-FLOW-04 | docs/FDD.md | Fluxo Técnico | Replay da DLQ (Dead Letter Queue) com role ADMIN (Administrator) | TRANSCRICAO | [09:36] Larissa |
| FDD-FLOW-05 | docs/FDD.md | Fluxo Técnico | DLQ preserva payload, motivo da falha e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-PAYLOAD-01 | docs/FDD.md | Contrato | Campos básicos do payload JSON (JavaScript Object Notation) | TRANSCRICAO | [09:43] Diego |
| FDD-HEADERS-01 | docs/FDD.md | Contrato | Headers X-Event-Id, X-Signature, X-Timestamp e X-Webhook-Id | TRANSCRICAO | [09:44] Diego e Sofia |
| FDD-ERROR-01 | docs/FDD.md | Matriz de Erros | Códigos no padrão WEBHOOK_* | TRANSCRICAO | [09:48] Larissa |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logger Pino existente | TRANSCRICAO | [09:29] Bruno |
| FDD-CONTRACT-01 | docs/FDD.md | Contrato | CRUD (Create, Read, Update, Delete) autenticado de webhooks | TRANSCRICAO | [09:31] Marcos; [09:33] Bruno |
| FDD-CONTRACT-02 | docs/FDD.md | Contrato | Histórico dos últimos 100 deliveries com payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRACT-03 | docs/FDD.md | Contrato | Replay administrativo auditado e restrito a ADMIN (Administrator) | TRANSCRICAO | [09:35] Larissa; [09:36] Sofia |
| FDD-CONTRACT-04 | docs/FDD.md | Contrato | Endpoint de rotação de secret com período de sobreposição de 24 horas | TRANSCRICAO | [09:21] Sofia |
| FDD-SEC-01 | docs/FDD.md | Segurança | Entregar assinaturas correspondentes às secrets atual e anterior durante a sobreposição | TRANSCRICAO | [09:21] Sofia |
| FDD-MODEL-01 | docs/FDD.md | Modelo de Dados | Secret do endpoint precisa ser recuperável para assinar o payload HMAC (Hash-based Message Authentication Code) | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia |
| FDD-MODEL-02 | docs/FDD.md | Modelo de Dados | Endpoint associa URL, customer, secret e estado ativo | TRANSCRICAO | [09:21] Bruno; [09:21] Sofia |
| FDD-MODEL-03 | docs/FDD.md | Modelo de Dados | Snapshot do payload é armazenado quando o evento entra na outbox | TRANSCRICAO | [09:52] Larissa |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout de entrega HTTP (Hypertext Transfer Protocol) de 10 segundos | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Limite de 64 KB (kilobytes), com erro em vez de truncamento | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| FDD-RES-03 | docs/FDD.md | Resiliência | Polling em processo separado, a cada 2 segundos | TRANSCRICAO | [09:09] Diego; [09:11] Diego |
| FDD-ORDER-01 | docs/FDD.md | Restrição | Ordenação por pedido depende de um único worker; não há garantia global com múltiplos workers | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Histórico deve registrar resultado, payload, resposta e tempo de resposta | TRANSCRICAO | [09:34] Marcos |
| CODE-001 | docs/FDD.md | Código Existente | `changeStatus` usa transação Prisma | CODIGO | src/modules/orders/order.service.ts |
| CODE-002 | docs/FDD.md | Código Existente | Transições e regras de estoque estão em módulo separado | CODIGO | src/modules/orders/order.status.ts |
| CODE-003 | docs/FDD.md | Código Existente | UUIDs são usados como padrão das entidades | CODIGO | prisma/schema.prisma |
| CODE-004 | docs/FDD.md | Código Existente | `requireRole` implementa autorização por role | CODIGO | src/middlewares/auth.middleware.ts |
| CODE-005 | docs/FDD.md | Código Existente | Middleware centraliza serialização de erros | CODIGO | src/middlewares/error.middleware.ts |
| CODE-006 | docs/FDD.md | Código Existente | AppError contém status e código padronizado | CODIGO | src/shared/errors/app-error.ts |
| CODE-007 | docs/FDD.md | Código Existente | Pino já é usado com redaction | CODIGO | src/shared/logger/index.ts |
| CODE-008 | docs/FDD.md | Código Existente | API (Application Programming Interface) monta módulos em `/api/v1` | CODIGO | src/app.ts |
| CODE-009 | docs/FDD.md | Código Existente | Router central registra módulos | CODIGO | src/routes/index.ts |
| CODE-010 | docs/adrs/ADR-006-reuso-padroes-projeto.md | Código Existente | Rotas usam Zod e autenticação normal | CODIGO | src/modules/orders/order.routes.ts |

# PRD (Product Requirements Document)

## Resumo e contexto da feature

O OMS (Order Management System) deverá entregar notificações outbound aos clientes B2B (Business-to-Business) quando o status de seus pedidos mudar. Três clientes iniciaram esta demanda e hoje dependem de polling em `GET /orders`.

Os webhooks serão recebidos pelos sistemas dos clientes; os clientes não enviam webhooks para esta feature.

## Problema e motivação

O polling periódico aumenta custo e latência nas integrações dos clientes. A solução deverá reduzir esse atraso sem acoplar chamadas externas à transação crítica de mudança de status.

O objetivo acordado é entregar a mudança em menos de 10 segundos na operação normal.

## Público-alvo e cenários de uso

**Público principal:**
- Operadores autenticados que cadastram integrações do customer.
- Administradores que reprocessam entregas da DLQ (Dead Letter Queue).
- Sistemas dos clientes B2B (Business-to-Business) que recebem pedidos assinados.

**Cenários:**
- Um pedido muda para `SHIPPED`; o cliente recebe somente o evento solicitado.
- Um destino fica fora do ar; o worker retenta e move para DLQ (Dead Letter Queue) após cinco falhas.
- Um operador consulta o histórico dos últimos deliveries.
- Um administrador reprocessa uma entrada da DLQ (Dead Letter Queue).
- Um cliente rotaciona secret mantendo compatibilidade por 24 horas.

## Objetivos e métricas de sucesso

- O evento deve ser entregue em até 10 segundos em condições normais.
- O worker deve iniciar um novo polling a cada 2 segundos.
- O sistema deve preservar a mudança de status mesmo quando o destino estiver indisponível.
- O replay administrativo deve exigir role `ADMIN` e ser registrado em log.
- Nenhum evento de status não assinado deverá atingir um destino registrado.

Métricas operacionais:
- Percentual de deliveries bem-sucedidas na primeira tentativa.
- Quantidade de eventos na DLQ (Dead Letter Queue) por cliente.
- Latência p95 entre a mudança de status e a resposta HTTP (Hypertext Transfer Protocol).
- Taxa de eventos duplicados observados pelo cliente.

## Escopo

### Incluído

- CRUD (Create, Read, Update, Delete) autenticado de configuração de webhook.
- Associação do webhook a um `customer_id`.
- Filtro por lista de status.
- Payload snapshot na outbox.
- Worker separado em polling.
- HMAC-SHA256 (Hash-based Message Authentication Code with Secure Hash Algorithm 256-bit) por endpoint.
- Rotação de secret com grace period de 24 horas.
- Retry e DLQ (Dead Letter Queue).
- Histórico de deliveries.
- Replay manual por administrador.
- TLS (Transport Layer Security) obrigatório.
- Limite de payload de 64 KB (kilobytes).

### Fora de escopo

- Inbound webhooks enviados pelos clientes.
- Notificações por email após falhas.
- Dashboard visual de clientes.
- Rate limiting de saída nesta fase.
- Garantia global de ordenação com múltiplos workers.
- Política automática de arquivamento de entregas (foi mencionada uma retenção aproximada de 30 dias, mas não foi fechada nesta fase).

## Requisitos funcionais

| ID (Identifier) | Requisito |
| --- | --- |
| PRD-FR-01 | Criar um webhook com URL (Uniform Resource Locator), secret gerada pela plataforma e customer associado. |
| PRD-FR-02 | Permitir seleção dos status que o webhook deseja receber. |
| PRD-FR-03 | Permitir consulta dos webhooks configurados para um customer. |
| PRD-FR-04 | Permitir edição da URL (Uniform Resource Locator), do estado ativo e dos status filtrados. |
| PRD-FR-05 | Permitir remoção de um webhook. |
| PRD-FR-06 | Inserir o evento na outbox na mesma transação da mudança de status. |
| PRD-FR-07 | Não inserir evento quando nenhum webhook daquele customer quiser o status novo. |
| PRD-FR-08 | Renderizar e armazenar o payload no momento da inserção da outbox. |
| PRD-FR-09 | Entregar eventos em JSON (JavaScript Object Notation) com os headers definidos no FDD (Feature Design Document). |
| PRD-FR-10 | Executar uma tentativa inicial imediata e até cinco retries, após 1m, 5m, 30m, 2h e 12h, respectivamente. Mover para a DLQ (Dead Letter Queue) somente após falha do retry após 12h. A contagem de tentativas totais, incluindo ou não a inicial, está em aberto no RFC (Request for Comments). |
| PRD-FR-11 | Mover eventos esgotados para a DLQ (Dead Letter Queue). |
| PRD-FR-12 | Permitir replay manual da DLQ (Dead Letter Queue) por usuário `ADMIN`. |
| PRD-FR-13 | Consultar os últimos 100 deliveries de um webhook, incluindo resultado, payload, resposta externa e tempo de resposta. |
| PRD-FR-14 | Solicitar rotação de secret pela API; durante 24 horas, os deliveries devem incluir assinaturas da secret nova e da anterior. |
| PRD-FR-15 | Identificar cada evento com `X-Event-Id` UUID (Universally Unique Identifier) estável. |

## Requisitos não funcionais

- HTTPS (Hypertext Transfer Protocol Secure) obrigatório para URL (Uniform Resource Locator) de webhook.
- Timeout HTTP (Hypertext Transfer Protocol) de 10 segundos.
- Payload máximo de 64 KB (kilobytes).
- Polling a cada 2 segundos.
- Secret exclusiva por endpoint.
- Logging Pino sem exposição de secrets.
- Worker em processo separado.
- At-least-once e deduplicação pelo receptor.

## Decisões e trade-offs principais

- Preferir consistência transacional em vez de entrega imediata síncrona.
- Preferir a simplicidade do MySQL a uma infraestrutura adicional de filas.
- Preferir at-least-once a exactly-once distribuído.
- Preferir DLQ (Dead Letter Queue) separada em vez de estado falhado misturado à outbox.
- Preferir secret por endpoint em vez de secret global.

## Dependências

- MySQL via Prisma.
- Instância própria de PrismaClient no worker.
- JWT (JSON Web Token) e roles existentes.
- Middleware centralizado de erros.
- Pino.
- Acesso HTTPS (Hypertext Transfer Protocol Secure) dos destinos.
- Biblioteca cliente HMAC-SHA256 (Hash-based Message Authentication Code with Secure Hash Algorithm 256-bit) do lado receptor.

## Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Destino fica indisponível por muitas horas | Alta | Médio | backoff, DLQ (Dead Letter Queue) e retry manual |
| Vazamento da secret | Média | Alto | secret por endpoint, revisão de segurança e rotação com grace period |
| Worker não processar a tempo | Média | Médio | polling de 2s, lotes pequenos e alertas de backlog |
| Destino receber entrega duplicada | Média | Médio | `X-Event-Id`, documentação de deduplicação e at-least-once explícito |
| Falha no replay de DLQ (Dead Letter Queue) | Baixa | Médio | autorização ADMIN (Administrator) e auditoria do replay |

## Critérios de aceitação

- O status pode mudar sem depender da disponibilidade do destino.
- Falha ao inserir a outbox faz rollback da mudança de status.
- Destinos recebem apenas status selecionados.
- Destinos não HTTPS (Hypertext Transfer Protocol Secure) são rejeitados.
- Payload acima de 64 KB (kilobytes) é rejeitado.
- Cada evento tem UUID (Universally Unique Identifier) estável em `X-Event-Id`.
- A assinatura corresponde ao payload HMAC-SHA256 (Hash-based Message Authentication Code with Secure Hash Algorithm 256-bit).
- A entrega segue a tentativa inicial e os retries após 1m, 5m, 30m, 2h e 12h; uma falha no retry após 12h move o evento para a DLQ (Dead Letter Queue).
- A falha final aparece na DLQ (Dead Letter Queue) e pode ser replayada por `ADMIN`.
- Histórico de delivery retorna payload, resposta, falha e tempo.
- O histórico mostra ao menos os últimos 100 registros elegíveis.

## Estratégia de testes e validação

- Testes unitários da máquina de estados e filtros por status.
- Testes da transação de `changeStatus` garantindo rollback conjunto da outbox.
- Testes do worker com destinos sucesso, timeout e erro HTTP (Hypertext Transfer Protocol).
- Testes da tentativa inicial, dos cinco intervalos de retry definidos e da movimentação para DLQ (Dead Letter Queue) após a falha do retry após 12h.
- Testes HMAC (Hash-based Message Authentication Code) com payload conhecido, secrets distintas e dupla assinatura durante a janela de rotação de 24 horas.
- Testes de validação HTTPS (Hypertext Transfer Protocol Secure) e limite de 64 KB (kilobytes).
- Testes de autenticação e autorização do replay por role.
- Testes ponta a ponta entre alteração de status e delivery.
- Revisão de segurança de pelo menos dois dias úteis antes do deploy.

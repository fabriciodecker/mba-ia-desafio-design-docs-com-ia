# ADR-006 - Reuso dos Padrões Existentes do Projeto

## Status

Aceita.

## Contexto

A aplicação já possui uma organização modular, autenticação JWT (JSON Web Token), autorização por role, validação Zod, erros padronizados, middleware centralizado e logging Pino.

O webhook deve ser integrado sem introduzir mecanismos paralelos para funções já existentes.

## Decisão

Criar o novo módulo proposto `src/modules/webhooks` seguindo o padrão existente de controller, service, repository, routes e schemas.

Reutilizar `AppError`, `error.middleware.ts`, `requireRole`, Zod, Pino e o prefixo `WEBHOOK_` nos códigos de erro do módulo. O replay administrativo exigirá role `ADMIN`. O worker terá seu próprio PrismaClient no mesmo processo Node separado da API (Application Programming Interface).

## Alternativas Consideradas

- **Criar padrões independentes para webhook:** descartado por duplicar autenticação, validação, erro e logging.
- **Executar o replay sem autorização administrativa:** descartado por permitir interferência em entregas e requerer auditoria.

## Consequências

**Positivas:**
- Consistência com os demais módulos.
- Menor custo de implementação e manutenção.
- Erros do módulo aproveitam serialização já centralizada.

**Negativas:**
- O módulo de webhooks precisa respeitar os contratos existentes do projeto.
- Requisitos específicos precisam ser implementados sem burlar os padrões gerais.
- A auditoria do replay depende de registro explícito no worker ou na API (Application Programming Interface).

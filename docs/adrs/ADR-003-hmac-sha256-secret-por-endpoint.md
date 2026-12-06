# ADR-003 - HMAC-SHA256 com Secret por Endpoint

## Status

Aceita.

## Contexto

Os webhooks entregam dados de pedidos para endpoints fora da infraestrutura da aplicação. O receptor precisa verificar autenticidade e integridade do payload.

Uma única secret global criaria um impacto amplo em caso de vazamento.

## Decisão

Assinar o corpo bruto do request com HMAC-SHA256 usando uma secret exclusiva por endpoint webhook.

Enviar a assinatura em `X-Signature`. Exigir HTTPS e oferecer rotação de secret com o período de graça da secret anterior de 24 horas.

## Alternativas Consideradas

- **Secret global da plataforma:** descartada porque o vazamento afetaria todos os clientes.
- **Webhook sem assinatura:** descartada por não permitir validar origem ou adulteração.
- **Assinatura sobre campos JSON já interpretados:** descartada em favor da assinatura sobre o corpo exato enviado.

## Consequências

**Positivas:**
- Isola comprometimentos por cliente.
- Permite migração segura durante rotações.
- O receptor pode verificar integridade usando bibliotecas comuns.

**Negativas:**
- Exige armazenamento protegido da secret e mecanismos seguros de rotação.
- Durante o grace period, duas secrets podem aceitar requisições.
- Clientes precisam implementar a verificação da assinatura.

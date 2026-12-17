# ADR-003 - HMAC-SHA256 (Hash-based Message Authentication Code with Secure Hash Algorithm 256-bit) com Secret por Endpoint

## Status

Aceita.

## Contexto

Os webhooks entregam dados de pedidos para endpoints fora da infraestrutura da aplicação. O receptor precisa verificar autenticidade e integridade do payload.

Uma única secret global criaria um impacto amplo em caso de vazamento.

## Decisão

Assinar o corpo bruto do request com HMAC-SHA256 (Hash-based Message Authentication Code with Secure Hash Algorithm 256-bit) usando uma secret exclusiva por endpoint webhook. Durante as 24 horas após a rotação, enviar `X-Signature` com a secret nova e `X-Signature-Previous` com a anterior; depois do grace period, enviar somente `X-Signature`.

Exigir HTTPS (Hypertext Transfer Protocol Secure). As secrets precisam ser armazenadas em formato recuperável e protegido, pois um hash não pode ser usado para calcular as assinaturas de saída. O mecanismo de cifragem e gestão da chave permanece em aberto.

## Alternativas Consideradas

- **Secret global da plataforma:** descartada porque o vazamento afetaria todos os clientes.
- **Webhook sem assinatura:** descartada por não permitir validar origem ou adulteração.
- **Assinatura sobre campos JSON (JavaScript Object Notation) já interpretados:** descartada em favor da assinatura sobre o corpo exato enviado.

## Consequências

**Positivas:**
- Isola comprometimentos por cliente.
- Permite migração durante a janela de rotação sem interromper a validação do receptor.
- O receptor pode verificar integridade usando bibliotecas comuns.

**Negativas:**
- Exige armazenamento protegido das secrets e mecanismos seguros de rotação.
- Durante o grace period, cada delivery inclui duas assinaturas que o receptor deve validar com as respectivas secrets.
- Clientes precisam implementar a verificação da assinatura.

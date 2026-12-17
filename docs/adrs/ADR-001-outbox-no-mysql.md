# ADR-001 - Outbox no MySQL

## Status

Aceita.

## Contexto

Quando um pedido muda de status, a aplicação atualiza o pedido, registra o histórico e pode alterar o estoque na mesma transação em `src/modules/orders/order.service.ts`. Uma chamada HTTP (Hypertext Transfer Protocol) síncrona dentro dessa transação poderia bloquear a operação e impedir o commit ou rollback correto quando um cliente estivesse indisponível.

A reunião decidiu que a entrega externa não pode determinar o sucesso da mudança de status. O projeto já usa MySQL via Prisma e não possui infraestrutura adicional de filas.

## Decisão

Usar o padrão Outbox no MySQL: dentro da transação de mudança de status, inserir uma linha da tabela de outbox com o snapshot do evento. Um worker separado lerá a outbox posteriormente.

O outbox falhar ao inserir deve abortar a transação principal, impedindo mudança de status sem registro do evento.

## Alternativas Consideradas

- **HTTP (Hypertext Transfer Protocol) síncrono no `changeStatus`:** descartado porque aumentaria acoplamento, latência e a chance de travar ou dar rollback em operações por indisponibilidade do cliente.
- **Redis Streams ou outra fila externa:** descartado para esta fase por adicionar infraestrutura e operação desnecessárias para um time pequeno.

## Consequências

**Positivas:**
- Atomicidade entre mudança de status e registro do evento.
- Sem dependência externa na transação principal.
- Reutilização do MySQL existente.

**Negativas:**
- Exige modelagem e operação de tabelas de outbox.
- Eventos ficam dependentes do polling do worker.
- Arquivamento de entregas entregues não faz parte desta fase.

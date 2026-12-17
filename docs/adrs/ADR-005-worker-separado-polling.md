# ADR-005 - Worker Separado em Polling

## Status

Aceita.

## Contexto

A API (Application Programming Interface) precisa receber alterações de status sem depender da disponibilidade de destinos externos. O projeto não tem filas, Redis ou listeners externos nativos suficientes.

MySQL não oferece um mecanismo externo equivalente ao NOTIFY/LISTEN, e triggers não notificam processos externos de forma adequada.

## Decisão

Executar um processo separado, criando `src/worker.ts` como novo entry point, consultando a outbox a cada 2 segundos. O processo processará lotes pequenos dos eventos pendentes mais antigos, usando uma nova instância de PrismaClient e a mesma `DATABASE_URL`.

O worker não será embutido no processo da API (Application Programming Interface).

## Alternativas Consideradas

- **Execução dentro do processo da API (Application Programming Interface):** descartada porque reiniciar a API (Application Programming Interface) perderia o worker e acoplaria operação da entrega à API (Application Programming Interface).
- **Trigger ou arquivo como mecanismo de notificação:** descartado como improvisação entre banco e processo externo.
- **Redis Streams:** descartado por exigir infraestrutura adicional.

## Consequências

**Positivas:**
- Mantém entrega externa independente da API (Application Programming Interface).
- Polling de 2 segundos atende a latência abaixo de 10 segundos.
- Usa a stack e conexão existentes.

**Negativas:**
- Introduz uma segunda entry point operacional.
- A garantia de ordem global não existe com múltiplos workers.
- Por enquanto, a ordem é implícita por `created_at` e por `order_id`, em um único worker.

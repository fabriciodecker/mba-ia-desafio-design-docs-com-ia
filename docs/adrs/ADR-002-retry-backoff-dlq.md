# ADR-002 - Retry com Backoff e DLQ

## Status

Aceita.

## Contexto

Os destinos externos podem ficar temporariamente indisponíveis. A entrega não deve bloquear o worker nem retornar ao estado pendente indefinidamente.

Na reunião foi acordado um teto de cinco tentativas e uma progressão que cubra indisponibilidade planejada de até várias horas.

## Decisão

Executar no máximo cinco tentativas por evento, com backoff após cada falha de `1 minuto`, `5 minutos`, `30 minutos`, `2 horas` e `12 horas`.

Após a quinta falha, mover o evento para uma tabela separada `webhook_dead_letter`, preservando payload, motivo e timestamp. Um endpoint administrativo permitirá replay manual.

## Alternativas Consideradas

- **Três tentativas:** descartada por cobertura insuficiente em indisponibilidades de duas horas.
- **Retry indefinido:** descartado por deixar eventos pendurados indefinidamente quando um cliente desaparece.
- **Falha registrada somente na outbox:** descartada em favor de uma tabela separada que mantém a outbox principal limpa.

## Consequências

**Positivas:**
- Recupera destinos temporariamente indisponíveis.
- Evita congestionamento eterno de eventos sem sucesso.
- Preserva evidências para diagnóstico e reprocessamento.

**Negativas:**
- A primeira falha pode levar quase 15 horas até a última tentativa.
- Exige lógica de agenda e políticas de replay.
- Replay manual pode gerar entregas duplicadas, compatíveis com at-least-once.

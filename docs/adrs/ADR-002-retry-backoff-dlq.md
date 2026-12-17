# ADR-002 - Retry com Backoff e DLQ (Dead Letter Queue)

## Status

Aceita.

## Contexto

Os destinos externos podem ficar temporariamente indisponíveis. A entrega não deve bloquear o worker nem retornar ao estado pendente indefinidamente.

Na reunião foi acordado um teto de cinco tentativas e a progressão `1m`, `5m`, `30m`, `2h`, `12h`. A lista de cinco intervalos conflita com o teto de cinco tentativas totais, pois a primeira tentativa é imediata.

## Decisão

Executar no máximo cinco tentativas totais por evento: uma inicial imediata e até quatro retries, com intervalos de `1 minuto`, `5 minutos`, `30 minutos` e `2 horas`. A reunião também citou `12 horas`, mas esse quinto intervalo exigiria uma sexta tentativa e, portanto, não é aplicado nesta interpretação.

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
- A janela máxima de retries é menor que a janela de quase 15 horas mencionada na reunião, pois a política prioriza o teto explícito de cinco tentativas totais.
- Exige lógica de agenda e políticas de replay.
- Replay manual pode gerar entregas duplicadas, compatíveis com at-least-once.

# ADR-002 - Retry com Backoff e DLQ (Dead Letter Queue)

## Status

Aceita.

## Contexto

Os destinos externos podem ficar temporariamente indisponíveis. A entrega não deve bloquear o worker nem retornar ao estado pendente indefinidamente.

Na reunião foi acordada a progressão de retry `1m`, `5m`, `30m`, `2h`, `12h`. Como a tentativa inicial é imediata, ainda é necessário confirmar se “cinco tentativas” significa cinco envios no total ou cinco retries após o envio inicial; essa questão está aberta no RFC.

## Decisão

Executar uma tentativa inicial imediata e, após cada falha, retries com esperas de `1 minuto`, `5 minutos`, `30 minutos`, `2 horas` e `12 horas`, nessa ordem. Se também falhar o envio após a espera de 12 horas, mover o evento para a DLQ. A contagem total de envios permanece sujeita à questão em aberto no RFC.

Após falha do retry executado depois do intervalo de `12 horas`, mover o evento para uma tabela separada `webhook_dead_letter`, preservando payload, motivo e timestamp. Um endpoint administrativo permitirá replay manual.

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
- A janela entre a primeira falha e o retry final é de aproximadamente 14 horas e 36 minutos.
- Exige lógica de agenda e políticas de replay.
- Replay manual pode gerar entregas duplicadas, compatíveis com at-least-once.

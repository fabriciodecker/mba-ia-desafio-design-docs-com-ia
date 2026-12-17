# ADR-004 - Entrega At-Least-Once com X-Event-Id

## Status

Aceita.

## Contexto

Falhas de rede podem ocorrer após o destino aceitar o request e antes da resposta chegar ao worker. Retry nesse cenário pode produzir a mesma entrega mais de uma vez.

Garantir exactly-once entre sistemas independentes exigiria coordenação e um protocolo mais complexo.

## Decisão

Adotar entrega at-least-once e gerar um UUID (Universally Unique Identifier) para cada evento na inserção da outbox. Enviar o UUID (Universally Unique Identifier) no header `X-Event-Id`, permitindo que clientes deduplicassem entregas repetidas.

## Alternativas Consideradas

- **Exactly-once distribuído:** descartado por exigir coordenação transacional entre a aplicação e o destino.
- **Retry sem identificador estável:** descartado porque o receptor não teria como distinguir repetição do mesmo evento.

## Consequências

**Positivas:**
- Remove ambiguidade sobre repetição em retries.
- Mantém uma identificação estável para logs e deduplicação.
- Segue um padrão reconhecido pelo mercado.

**Negativas:**
- Entregas duplicadas continuam possíveis.
- A responsabilidade de deduplicação fica com o receptor.
- O projeto não pode garantir entrega global exatamente uma vez.

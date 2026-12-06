# Design Docs: Sistema de Webhooks de Notificacao de Pedidos

## Sobre o desafio

Este desafio transforma a reuniao tecnica registrada em `TRANSCRICAO.md` em um pacote documental acionavel para implementar webhooks outbound no OMS. O trabalho nao altera a aplicacao: usa a transcricao e o codigo existente como fontes para separar decisoes fechadas, requisitos, alternativas descartadas e pontos em aberto.

## Ferramentas de IA utilizadas

- **Copilot SDK in VS Code:** usada para ler a transcricao e o codigo, produzir os documentos Markdown, aplicar revisao cruzada e manter o Tracker alinhado as fontes.
- **Git:** usada para verificar o estado do repositorio e confirmar que o trabalho permaneceu limitado a documentacao.

Nenhum agente externo foi usado para concluir o pacote nesta sessao.

## Workflow adotado

O trabalho comecou pela extracao de evidencias da transcricao e pelo mapeamento dos componentes reais do projeto.

Na sequencia:

1. Foram formalizados seis ADRs para cobrir todas as decisoes arquiteturais principais.
2. Foi escrito o RFC com proposta, alternativas, riscos e questoes em aberto.
3. Foi criado o FDD com fluxos, contratos HTTP, erros, resiliencia e integracao.
4. Foi consolidado o PRD com problema, metricas, escopo e requisitos.
5. Foi preenchido o Tracker com timestamps da reuniao e caminhos reais do codigo.
6. Este README foi produzido por ultimo.

## Prompts customizados

### Prompt de extracao de decisoes

```text
Leia a transcricao e o codigo existente. Liste somente decisoes fechadas,
requisitos explicitos, exclusoes e pontos em aberto. Para cada item,
indique timestamp/nome do falante ou caminho real do codigo.
Nao transforme sugestoes futuras ou alternativas descartadas em requisitos.
```

### Prompt de geracao dos ADRs

```text
Produza ADRs MADR separados para outbox no MySQL, retry/DLQ,
HMAC-SHA256 por endpoint, at-least-once com X-Event-Id,
worker separado em polling e reuso dos padroes do projeto.
Cada ADR deve conter Status, Contexto, Decisao, Alternativas Consideradas
e Consequencias positivas e negativas. Use apenas fontes da transcricao
e referencias reais ao codigo.
```

### Prompt de revisao do Tracker

```text
Faca uma revisao de rastreabilidade dos documentos gerados.
Remova afirmacoes sem fonte identificavel. Garanta pelo menos 70% de
linhas com TRANSCRICAO e timestamp valido, pelo menos cinco linhas com
CODIGO e caminhos existentes, e pelo menos 80% de cobertura dos itens.
```

## Iteracoes e ajustes

Foram realizadas quatro iteracoes principais:

1. **Separacao das alturas dos documentos:** a organizacao inicial poderia misturar payloads e fluxos no RFC. Esses detalhes foram movidos para o FDD.
2. **Correcao da rastreabilidade:** itens sem timestamp ou sem caminho real foram removidos ou ligados a uma fonte identificavel no Tracker.
3. **Limitacao do escopo:** email, dashboard, rate limiting imediato e escala com multiplos workers foram classificados como futuro ou em aberto, nao como requisito fechado.
4. **Aumento da acionabilidade:** o FDD recebeu contratos completos de request/response, status codes, matriz `WEBHOOK_*`, integracao com arquivos reais e criterios tecnicos.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [PRD](docs/PRD.md) - problema, publico, escopo e criterios de produto.
2. [RFC](docs/RFC.md) - proposta arquitetural e alternativas.
3. [ADRs](docs/adrs/README.md) - decisoes formais isoladas.
4. [FDD](docs/FDD.md) - implementacao detalhada e contratos.
5. [Tracker](docs/TRACKER.md) - rastreabilidade das afirmacoes.
6. [Transcricao](TRANSCRICAO.md) - fonte literal da reuniao.

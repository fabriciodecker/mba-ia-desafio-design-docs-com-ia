# Design Docs: Sistema de Webhooks de Notificacao de Pedidos

## Sobre o desafio

Este desafio transforma a reuniao tecnica registrada em `TRANSCRICAO.md` em um pacote documental acionavel para implementar webhooks outbound no OMS (Order Management System). O trabalho nao altera a aplicacao: usa a transcricao e o codigo existente como fontes para separar decisoes fechadas, requisitos, alternativas descartadas e pontos em aberto.

## Ferramentas de IA (Inteligência Artificial) utilizadas

- **Copilot SDK (Software Development Kit) in VS (Visual Studio) Code:** usada para ler a transcricao e o codigo, produzir os documentos Markdown, aplicar revisao cruzada e manter o Tracker alinhado as fontes.
- **Git:** usada para verificar o estado do repositorio e confirmar que o trabalho permaneceu limitado a documentacao.

Nenhum agente externo foi usado para concluir o pacote nesta sessao.

## Workflow adotado

O trabalho comecou pela extracao de evidencias da transcricao e pelo mapeamento dos componentes reais do projeto.

Na sequencia:

1. Foram formalizados seis ADRs para cobrir todas as decisoes arquiteturais principais.
2. Foi escrito o RFC (Request for Comments) com proposta, alternativas, riscos e questoes em aberto.
3. Foi criado o FDD (Feature Design Document) com fluxos, contratos HTTP (Hypertext Transfer Protocol), erros, resiliencia e integracao.
4. Foi consolidado o PRD (Product Requirements Document) com problema, metricas, escopo e requisitos.
5. Foi preenchido o Tracker com timestamps da reuniao e caminhos reais do codigo.
6. Este README foi produzido por ultimo.

## Prompts customizados

Os prompts nao sao pedidos independentes para “gerar documentos”. Eles formam um fluxo: primeiro extraem evidencias da transcricao e do codigo; depois usam esse inventario para redigir ADRs, RFC, FDD e PRD; por fim, revisam a rastreabilidade e a consistencia entre os arquivos. Assim, cada prompt tem um documento de destino e recebe como entrada os resultados das etapas anteriores.

### 1. Extracao de evidencias — entrada para todos os documentos

Este prompt evita que sugestoes, alternativas descartadas e decisoes fechadas sejam misturadas. A saida e um inventario de fatos que pode ser reutilizado na escrita e no Tracker.

```text
Leia TRANSCRICAO.md e explore o codigo existente. Produza uma tabela com:
ID temporario, tipo (requisito, decisao fechada, alternativa descartada,
questao em aberto ou fato do codigo), afirmacao, evidencia exata,
timestamp e falante ou caminho de arquivo.

Separe explicitamente o que foi decidido, sugerido, descartado ou adiado.
Nao transforme sugestoes em requisitos. Nao resolva silenciosamente
contradicoes: mostre os trechos conflitantes e pergunte qual interpretacao
deve ser adotada. Nao invente fatos nem caminhos de codigo.
```

### 2. ADRs — decisoes arquiteturais

```text
Use o inventario de evidencias para criar um arquivo ADR por decisao
arquitetural fechada em docs/adrs/. Siga MADR: Status, Contexto, Decisao,
Alternativas Consideradas e Consequencias positivas e negativas.

Cubra outbox no MySQL, retry/DLQ, HMAC-SHA256 por endpoint,
at-least-once com X-Event-Id, worker separado e reuso dos padroes existentes.
Inclua pelo menos uma alternativa real e seu trade-off por ADR. Cite a
origem de cada afirmacao. Nao apresente como aceita uma decisao ainda
ambigua; sinalize-a para revisao.
```

### 3. RFC e PRD — proposta tecnica e requisitos de produto

```text
Com base no inventario e nos ADRs aceitos, produza docs/RFC.md e
docs/PRD.md como documentos diferentes.

No RFC, mantenha nivel de arquitetura: proposta, pelo menos duas
alternativas discutidas, trade-offs, riscos, revisores da reuniao e
questoes que continuam abertas. Nao copie contratos ou fluxos detalhados
do FDD.

No PRD, descreva problema, publico, escopo, requisitos funcionais e nao
funcionais, metricas, riscos e criterios de aceite. Inclua pelo menos
oito requisitos funcionais e um objetivo quantitativo. Marque como fora
de escopo itens efetivamente descartados ou adiados. Para cada afirmacao,
use somente uma evidencia do inventario; se nao houver, remova ou marque
como questao em aberto.
```

### 4. FDD — especificacao acionavel para implementacao

```text
Use docs/PRD.md, docs/RFC.md, os ADRs aceitos, TRANSCRICAO.md e o codigo
existente para produzir docs/FDD.md. Detalhe os fluxos de outbox, worker,
retry e DLQ; contratos HTTP com exemplos de request/response e status;
headers, erros WEBHOOK_*, resiliencia, observabilidade e criterios tecnicos.

Na integracao, cite pelo menos quatro caminhos que existam no repositorio
e explique o papel de cada um. Se propuser arquivos novos, identifique-os
como "a criar"; nao os descreva como existentes. Mantenha no FDD os detalhes
de implementacao, sem duplicar o nivel de detalhe no RFC. Toda regra deve
ser rastreavel; ambiguidades devem permanecer explicitas ate serem decididas.
```

### 5. Tracker e revisao cruzada — verificacao final

```text
Compare docs/PRD.md, docs/RFC.md, docs/FDD.md e todos os ADRs com o
inventario de evidencias. Atualize docs/TRACKER.md com uma linha para cada
requisito, decisao, restricao, trade-off ou contrato identificavel, usando
o formato exigido pelo desafio.

Calcule a cobertura contando primeiro os itens identificaveis nos
documentos e depois quantos possuem linha no Tracker; nao use a quantidade
de linhas do Tracker como denominador. Valide timestamps [hh:mm] e falantes,
caminhos de codigo existentes, o percentual minimo de fontes TRANSCRICAO,
e marque arquivos novos como propostas. Aponte contradicoes entre
documentos, afirmacoes sem fonte e detalhes duplicados; nao corrija uma
contradicao escolhendo um lado sem decisao registrada.
```

## Iteracoes e ajustes

Foram realizadas cinco iteracoes principais:

1. **Separacao das alturas dos documentos:** a organizacao inicial poderia misturar payloads e fluxos no RFC (Request for Comments). Esses detalhes foram movidos para o FDD (Feature Design Document).
2. **Correcao da rastreabilidade:** itens sem timestamp ou sem caminho real foram removidos ou ligados a uma fonte identificavel no Tracker.
3. **Limitacao do escopo:** email, dashboard, rate limiting imediato e escala com multiplos workers foram classificados como futuro ou em aberto, nao como requisito fechado.
4. **Aumento da acionabilidade:** o FDD (Feature Design Document) recebeu contratos completos de request/response, status codes, matriz `WEBHOOK_*`, integracao com arquivos reais e criterios tecnicos.
5. **Revisao cruzada final:** foi explicitada a interpretacao de cinco tentativas totais diante da progressao ambigua da reuniao, detalhada a rotacao com dupla assinatura, completado o contrato do historico e ampliada a rastreabilidade.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [PRD (Product Requirements Document)](docs/PRD.md) - problema, publico, escopo e criterios de produto.
2. [RFC (Request for Comments)](docs/RFC.md) - proposta arquitetural e alternativas.
3. [ADRs](docs/adrs/README.md) - decisoes formais isoladas.
4. [FDD (Feature Design Document)](docs/FDD.md) - implementacao detalhada e contratos.
5. [Tracker](docs/TRACKER.md) - rastreabilidade das afirmacoes.
6. [Transcricao](TRANSCRICAO.md) - fonte literal da reuniao.

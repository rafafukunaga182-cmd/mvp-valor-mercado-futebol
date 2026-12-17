# Quanto vale um jogador? Idade, desempenho e contexto de liga no valor de mercado do futebol sul-americano (2024)

MVP da pós-graduação em **Análise de Dados e Boas Práticas** — análise exploratória e pré-processamento de dados (sem treino de modelos).

**Autor:** Rafael Akira Fukunaga — **Matrícula:** 4052026000496

## Abrir no Google Colab

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rafafukunaga182-cmd/mvp-valor-mercado-futebol/blob/main/MVP_Valor_de_Mercado_Futebol.ipynb)

Em um ambiente novo do Colab, basta executar todas as células na ordem (*Ambiente de execução → Executar tudo*). Os dados são lidos diretamente deste repositório, sem conta pessoal nem credenciais.

## Problema e perguntas

Cada linha da base analítica é um **jogador** (2.729 jogadores de 88 clubes). O trabalho investiga como o valor de mercado do Transfermarkt se relaciona com a idade, o desempenho e o contexto competitivo:

- **H1** — o valor mediano tem forma de "U invertido" com a idade.
- **H2** — gols + assistências por 90 min e nota média do Sofascore se associam positivamente ao valor em jogadores de linha, mas não em goleiros.
- **H3** — ter atuado na Série A brasileira em 2024 se associa a valor maior, mesmo com nota comparável.

## Estrutura do repositório

| Caminho | Conteúdo |
|---|---|
| `MVP_Valor_de_Mercado_Futebol.ipynb` | Notebook-relatório (código, resultados, interpretações, decisões D1–D4, checklist) |
| `dados/` | Quatro CSV de origem usados: `players_tm`, `performance_tm`, `market_value`, `statistics_player` |
| `dados_preparados/jogadores_preparado.csv` | Base final (1 linha por jogador), gerada pelo notebook |
| `requirements.txt` | Dependências (versões mínimas) |

## Dados

- **Fontes:** [Transfermarkt](https://www.transfermarkt.com) e [Sofascore](https://www.sofascore.com), coletados até 21/10/2024.
- **Período:** valores de mercado até 16/10/2024; desempenho da temporada 2024; partidas do Sofascore de 02/04/2024 a 12/10/2024.
- **Não usados:** `statistics_game.csv` e `partidas_sofascore.csv` (nível de partida e de time) fazem parte do conjunto original, mas não respondem às perguntas deste trabalho.
- **Uso:** exclusivamente acadêmico e não comercial; os sites de origem têm termos de uso próprios. O dicionário completo das variáveis está na Seção 2.2 do notebook.

## Dependências

Python 3 com pandas, numpy, matplotlib, seaborn e scipy (todos já instalados no Colab). Testado com pandas 2.2.3 e 3.0.5, numpy 2.2 e 2.5, matplotlib 3.11, seaborn 0.13 e scipy 1.18. A única aleatoriedade (intervalos de confiança por *bootstrap*) usa a semente `SEED = 42`.

Para executar localmente: `pip install -r requirements.txt`, abrir o notebook na pasta que contém `dados/` e executar todas as células.

## Declaração de uso de IA

O trabalho usou o assistente Claude (Anthropic) na exploração dos dados, na escrita do código e dos textos e na execução de verificação. Detalhes na Seção 6.4 do notebook.

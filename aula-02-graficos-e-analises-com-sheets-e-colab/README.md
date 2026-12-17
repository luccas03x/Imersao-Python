# Aula 02 — Gráficos e análises com Google Sheets, Colab e pandas

A aula tem duas partes. Na primeira, é criada uma aba `Análises` na planilha `acoes_pura`, com resumos e gráficos dos dados preparados na [Aula 01](../aula-01-analise-exploratoria-google-sheets/). Na segunda, começa o trabalho com Python no Google Colab.

## Parte 1 — Aba `Análises` no Google Sheets

### Resumo geral

| Célula | Descrição | Fórmula |
| --- | --- | --- |
| B1 | Maior variação em R$ | `=MAX(Principal!O:O)` |
| C1 | Empresa com a maior variação | `=VLOOKUP(B1;Principal!O:R;3;0)` |
| B2 | Menor variação em R$ | `=MIN(Principal!O:O)` |
| C2 | Empresa com a menor variação | `=VLOOKUP(B2;Principal!O:R;3;0)` |
| B3 | Média | `=AVERAGE(Principal!O:O)` |
| B4 | Média de quem subiu | `=AVERAGEIF(Principal!P:P;"Subiu";Principal!O:O)` |
| B5 | Média de quem desceu | `=AVERAGEIF(Principal!P:P;"Desceu";Principal!O:O)` |

### Variação por segmento

| Coluna | Fórmula (primeira linha) |
| --- | --- |
| Segmento (lista sem repetições) | `=UNIQUE(Principal!R:R)` |
| Variação | `=SUMIF(Principal!R:R;A11;Principal!O:O)` |
| Variação de quem subiu | `=SUMIFS(Principal!O:O;Principal!R:R;A11;Principal!P:P;"Subiu")` |

### Variação por resultado

| Coluna | Fórmula (primeira linha) |
| --- | --- |
| Resultado | Subiu, Estável e Desceu |
| Variação $ | `=SUMIF(Principal!P:P;A51;Principal!O:O)` |

Abaixo das três linhas, há um total que soma os resultados.

### Análise por faixa etária

| Coluna | Fórmula (primeira linha) |
| --- | --- |
| Faixa etária | `=UNIQUE(Principal!T2:T82)` |
| Variação $ | `=SUMIF(Principal!T:T;A59;Principal!O:O)` |
| Quantidade de empresas | `=COUNTIF(Principal!T:T;A59)` |

### Gráficos

- **Pizza**: "Variação de quem subiu versus Segmento", que mostra quais segmentos puxaram a alta.
- **Barras**: "Variação $ versus Resultado", que compara o quanto as ações que subiram ganharam com o quanto as que caíram perderam.

### Funções usadas

| Google Sheets (inglês) | Equivalente em português | O que faz |
| --- | --- | --- |
| `MAX` / `MIN` | `MÁXIMO` / `MÍNIMO` | Maior e menor valor |
| `AVERAGE` | `MÉDIA` | Média |
| `AVERAGEIF` | `MÉDIASE` | Média com uma condição |
| `SUMIF` / `SUMIFS` | `SOMASE` / `SOMASES` | Soma com uma ou mais condições |
| `COUNTIF` | `CONT.SE` | Contagem com condição |
| `UNIQUE` | `ÚNICO` | Lista sem valores repetidos |
| `VLOOKUP` | `PROCV` | Busca um valor em outra tabela |

## Parte 2 — Primeiros passos no Google Colab

📓 Notebook: [`aula_02.ipynb`](aula_02.ipynb)

1. Criação de um notebook no Google Colab.
2. Upload da planilha [`dados/acoes_pura.xlsx`](../dados/acoes_pura.xlsx) para a pasta `/content`.
3. Importação do **pandas** e leitura das abas da planilha com `pd.read_excel(..., sheet_name=...)`.

O trabalho em Python continua na [Aula 03](../aula-03-manipulacao-de-dados-com-python/).

## Extra

O fim da aula mostra o complemento **SheetGPT**, que leva o ChatGPT para dentro do Google Sheets. Essa parte não tem fórmulas nem código.

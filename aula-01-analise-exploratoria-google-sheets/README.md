# Aula 01 — Análise Exploratória com Google Sheets

Esta aula não tem código Python. Toda a análise é feita no Google Sheets, numa planilha (`acoes_pura`) com dados de ações da B3 do dia 26/01/2024.

## Abas da planilha

| Aba | Conteúdo |
| --- | --- |
| `Origem_Bases` | Dados originais, como vieram da fonte |
| `Principal` | Base de trabalho, onde as colunas calculadas são criadas |
| `Total_de_acoes` | Código do ativo e quantidade teórica de ações |
| `Ticker` | Código do ativo e nome da empresa |
| `Chatgpt` | Nome da empresa, segmento e idade (preenchida com ajuda do ChatGPT) |

## Colunas calculadas na aba `Principal`

| Coluna | Nome | Fórmula (linha 2) |
| --- | --- | --- |
| L | Variação % | `=D2/100` |
| M | Valor Inicial (R$) | `=C2/(L2+1)` |
| N | Quantidade de ações | `=vlookup(A2;Total_de_acoes!A:B;2;0)` |
| O | Variação $ | `=(C2-M2)*N2` |
| P | Resultado | `=if(O2>0;"Subiu";if(O2<0;"Desceu";"Estável"))` |
| Q | Nome da empresa | `=vlookup(A2;Ticker!A:B;2;0)` |
| R | Segmento | `=vlookup(Q2;Chatgpt!A:C;2;0)` |
| S | Idade | `=VLOOKUP(Q2;Chatgpt!A:C;3;0)` |
| T | Cat_Idade | `=if(S2>100;"Mais de 100";if(S2<50;"Menos de 50";"Entre 50 e 100"))` |

As fórmulas são preenchidas até a linha 82, uma linha para cada ativo.

### O que cada passo faz

- **Variação %**: converte a variação do dia (coluna D, em %) para decimal.
- **Valor Inicial**: recupera o preço de abertura a partir do preço final e da variação: `final / (1 + variação)`.
- **Quantidade de ações**: busca a quantidade teórica de cada ativo na aba `Total_de_acoes` usando `PROCV` (`VLOOKUP`).
- **Variação $**: quanto o valor de mercado do ativo mudou no dia: `(final − inicial) × quantidade`.
- **Resultado**: classifica o ativo como "Subiu", "Desceu" ou "Estável" com `SE` (`IF`) aninhado.
- **Nome, Segmento e Idade**: mais buscas com `PROCV`. Os segmentos e as idades das empresas foram gerados pelo ChatGPT a partir deste prompt:

  > Considerando a tabela abaixo com nomes de empresas, pode preencher duas novas colunas com o segmento e a idade em anos?

- **Cat_Idade**: agrupa as empresas em três faixas de idade.

## Extra

No fim da aula há um conteúdo extra sobre o uso do ChatGPT e do Google Gemini. Ele não tem fórmulas nem código.

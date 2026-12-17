# Aula 03 — Manipulação de Dados com bibliotecas Python

Nesta aula, a análise feita no Google Sheets na [Aula 01](../aula-01-analise-exploratoria-google-sheets/) é refeita em Python, usando **pandas** e **Plotly** no Google Colab.

📓 Notebook: [`aula_03.ipynb`](aula_03.ipynb)

## O que é feito

1. **Importação**: leitura das abas `Principal`, `Total_de_acoes`, `Ticker` e `Chatgpt` do arquivo `acoes_pura.xlsx` com `pd.read_excel`.
2. **Seleção e renomeação**: o código mantém só as colunas necessárias e as renomeia com `.rename()`.
3. **Colunas calculadas**: variação percentual e valor inicial de cada ação.
4. **Merge**: equivalente ao `PROCV` da planilha. Traz a quantidade teórica de ações, o nome da empresa, o segmento e a idade com `.merge(..., how='left')`.
5. **Função lambda**: classifica cada ativo em "Subiu", "Desceu" ou "Estável", e cada empresa em faixas de idade, com `.apply(lambda x: ...)`.
6. **Estatísticas**: maior, menor e média da variação em R$, no geral e separadas por quem subiu e quem desceu.
7. **Agrupamentos**: soma da variação por segmento e por resultado com `.groupby()`.
8. **Gráfico**: barras com `plotly.express`.

## Como rodar

1. Abra o notebook no Google Colab.
2. Faça upload do arquivo [`dados/acoes_pura.xlsx`](../dados/acoes_pura.xlsx) deste repositório para a pasta `/content`.
3. Execute as células em ordem.

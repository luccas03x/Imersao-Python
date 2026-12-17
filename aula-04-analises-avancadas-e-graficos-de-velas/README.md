# Aula 04 — Análises avançadas e Gráficos de velas

Download de cotações da **PETR4** (ano de 2023) pela API do Yahoo Finance e construção de gráficos de candlestick (velas) de três formas diferentes.

📓 Notebook: [`aula_04.ipynb`](aula_04.ipynb)

## O que é feito

1. **Instalação**: `!pip install mplfinance` (o Colab não traz essa biblioteca instalada).
2. **Download dos dados**: `yf.download('PETR4.SA', start='2023-01-01', end='2023-12-31')`.
3. **Tratamento**: renomeia as colunas para português e o índice para `Data`.
4. **Gráfico de linha** do preço de fechamento com o `.plot()` do pandas.
5. **Candlestick "na mão" com Matplotlib**:
   - converte as datas com `mdates.date2num`;
   - usa um laço `for` para desenhar cada vela, com a mecha (`ax.plot`) e o corpo (`plt.Rectangle`), verde quando a ação subiu e vermelha quando caiu;
   - calcula as médias móveis de 7 e 14 dias com `.rolling(window=...).mean()`.
6. **Candlestick com Plotly**: `make_subplots` com o gráfico de velas, as médias móveis e o volume transacionado num gráfico interativo.
7. **Candlestick com mplfinance**: o mesmo gráfico em uma única linha com `mpf.plot(..., type='candle', volume=True, mav=(7,14), style='brasil')`.

## Bibliotecas

`pandas` · `yfinance` · `matplotlib` · `mplfinance` · `plotly`

## Observações

- Nas versões mais recentes do `yfinance`, o `download` mudou de formato: não traz mais `Adj Close` por padrão e devolve as colunas em dois níveis. O notebook tem uma nota explicando como baixar no formato antigo, para que a célula que renomeia as colunas funcione.
- Dois comentários longos aparecem cortados na lateral da tela no vídeo. O final deles foi completado no notebook.

# Aula 05 — Previsão de Séries Temporais de Ações

Uso de **Machine Learning** para prever o preço de fechamento de uma ação com o **Prophet**, a biblioteca de séries temporais da Meta.

📓 Notebook: [`aula_05.ipynb`](aula_05.ipynb)

## O que é feito

1. **Download**: cotações da Johnson & Johnson (`JNJ`) de 2020 a 2023 com `yfinance`.
2. **Treino e teste**: os dados até 31/07/2023 servem para treinar o modelo, e o restante de 2023 para comparar com a previsão.
3. **Preparação**: o Prophet exige as colunas `ds` (data) e `y` (valor).
4. **Modelo**: `Prophet` com sazonalidade semanal e anual, mais os feriados dos EUA (`add_country_holidays`).
5. **Previsão**: `make_future_dataframe(periods=150)` e `predict`.
6. **Gráfico**: dados de treino, dados reais do período de teste e a previsão, com uma linha vermelha marcando o início da previsão.

## Bibliotecas

`pandas` · `yfinance` · `matplotlib` · `prophet`

## Extra

O resto da aula traz conversas sobre carreira no mercado de dados e IA e uma demonstração de criação de site com IA. Essa parte não tem código.

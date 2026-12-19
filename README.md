<h1 align="center">Imersão Python</h1>

<p align="center">
  Do Excel à análise de dados: planilhas, pandas, gráficos de candlestick e previsão de preços de ações com Machine Learning.
</p>

## 📌 Sobre

Fiz esses projetos acompanhando as aulas da **Imersão Python: do Excel à Análise de Dados**, da **Alura**. A imersão parte de uma base de ações da B3 no Google Sheets e, aula a aula, leva a mesma análise para o Python no Google Colab, até chegar em gráficos financeiros e previsão de séries temporais.

| Aula | Tema | O que tem na pasta |
|---|---|---|
| 1 | [**Análise exploratória com Google Sheets**](aula-01-analise-exploratoria-google-sheets/) | Fórmulas da planilha: `PROCV`, `SE` aninhado e colunas calculadas |
| 2 | [**Gráficos e análises com Sheets, Colab e pandas**](aula-02-graficos-e-analises-com-sheets-e-colab/) | Fórmulas de resumo (`SOMASE`, `MÉDIASE`, `ÚNICO`...), gráficos e primeiro notebook |
| 3 | [**Manipulação de dados com Python**](aula-03-manipulacao-de-dados-com-python/) | Notebook refazendo a análise da planilha com pandas e Plotly |
| 4 | [**Análises avançadas e gráficos de velas**](aula-04-analises-avancadas-e-graficos-de-velas/) | Notebook com dados do Yahoo Finance e candlestick em Matplotlib, Plotly e mplfinance |
| 5 | [**Previsão de séries temporais**](aula-05-previsao-de-series-temporais/) | Notebook com previsão do preço de uma ação usando o Prophet |

## ✨ Destaques

**Planilhas (Aulas 1 e 2)**

- Colunas calculadas de **variação**, **valor inicial** e **variação em R$** de cada ação.
- Cruzamento de abas com `PROCV` e classificação com `SE` aninhado.
- Resumos por **segmento**, **resultado** e **faixa etária** com `SOMASE`, `SOMASES`, `MÉDIASE`, `CONT.SE` e `ÚNICO`.
- Uso do **ChatGPT** para preencher o segmento e a idade das empresas.

**Python (Aulas 3, 4 e 5)**

- Leitura de planilhas com `pd.read_excel`, `merge` (o "PROCV do pandas"), `apply` com `lambda` e `groupby`.
- Download de cotações pela API do **Yahoo Finance** (`yfinance`).
- **Gráfico de candlestick** de três jeitos: desenhado vela por vela no Matplotlib, interativo no Plotly e em uma linha com o mplfinance.
- **Médias móveis** de 7 e 14 dias.
- **Previsão de preço** com o Prophet, comparando a previsão com o que realmente aconteceu.

## ▶️ Como executar

Os notebooks foram feitos no **Google Colab**:

1. Abra o notebook da aula aqui no GitHub e clique no botão **Open in Colab** que fica no topo dele.
2. Nas aulas 2 e 3, faça upload da planilha [`dados/acoes_pura.xlsx`](dados/acoes_pura.xlsx) para a pasta `/content` (ícone de pasta na barra lateral).
3. Execute as células em ordem.

As aulas 4 e 5 não precisam da planilha: os dados vêm direto da internet pelo `yfinance`.

## 🔧 O que mudou na revisão

Para montar o repositório, eu contei com a ajuda do **Claude**, que leu o código das aulas gravadas, remontou a planilha e corrigiu o que tinha parado de funcionar. Estas são as diferenças em relação ao que aparece nas aulas:

- **A planilha não é a original.** A `acoes_pura.xlsx` é material da Alura, e eu não tinha o arquivo. A versão da pasta `dados/` foi remontada a partir do que aparece nas aulas: as 81 ações do dia 26/01/2024, com preço de fechamento, variação do dia, quantidade teórica de ações, nome, segmento e idade de cada empresa. Os totais batem com os das aulas (variação total de R$ 13.380.407.048,83). Ela tem só as colunas que o código usa.
- **Dados de 7 empresas preenchidos à parte.** O segmento e a idade da Eneva, WEG, SLC Agrícola, Allos, CCR, Cogna e ISA CTEEP não aparecem nos vídeos. Preenchi com informações públicas. Isso não muda os totais.
- **O download das cotações tinha parado de funcionar.** A biblioteca `yfinance` mudou o formato dos dados desde a gravação: não traz mais a coluna `Adj Close` por padrão e devolve as colunas em dois níveis. Com isso, as aulas 4 e 5 davam erro. Acrescentei `auto_adjust=False` e `multi_level_index=False` ao `yf.download`, e na aula 4 uma linha que coloca as colunas na ordem certa antes de renomear.
- **Comentários cortados na tela.** Na aula 4, dois comentários longos saem cortados na lateral do vídeo. Completei o final deles.
- **Import do Plotly no começo.** Na aula 3, o `import plotly.express as px` estava na célula do gráfico. Passei para a célula de imports, junto com o pandas.
- **Notebooks mais fáceis de ver e de rodar.** Acrescentei títulos de seção, notas explicativas e o botão **Open in Colab** em cada notebook, e salvei os notebooks já executados, para os resultados e gráficos aparecerem direto no GitHub.

## 🛠️ Tecnologias

- Google Sheets
- Google Colab
- Python
- pandas
- Matplotlib
- Plotly
- mplfinance
- yfinance
- Prophet
- ChatGPT

## 🧠 O que eu aprendi

- Fazer **análise exploratória** numa planilha com fórmulas de busca, condição e resumo
- Montar **gráficos** de pizza e de barras no Google Sheets
- Usar o **Google Colab** e importar planilhas com o **pandas**
- Selecionar, renomear e criar colunas, juntar tabelas com `merge` e agrupar com `groupby`
- Escrever **funções lambda** com `apply` para classificar linhas
- Consumir uma **API** de dados financeiros com o `yfinance`
- Ler um **gráfico de candlestick** e calcular **médias móveis**
- Usar **laços `for`** e **condicionais** para desenhar um gráfico do zero
- Separar dados em **treino e teste** e fazer uma **previsão** com Machine Learning
- Usar **IA generativa** (ChatGPT e Gemini) para apoiar a análise e gerar código

## 🙏 Créditos

Esse é um projeto de estudo feito acompanhando as aulas da **Imersão Python: do Excel à Análise de Dados**, da [**Alura**](https://www.alura.com.br/). A base de ações, as análises e o código vieram do material das aulas.

A planilha da pasta `dados/` foi remontada a partir do que aparece nos vídeos. As cotações das aulas 4 e 5 vêm do [**Yahoo Finance**](https://finance.yahoo.com/), pela biblioteca `yfinance`.

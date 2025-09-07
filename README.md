# Time Series Visualizer 📈

Este projeto utiliza Python para analisar e visualizar dados de séries temporais a partir de um conjunto de dados de visualizações de página diárias do fórum do freeCodeCamp.org, de maio de 2016 a dezembro de 2019. O objetivo é usar Pandas, Matplotlib e Seaborn para identificar tendências de crescimento e padrões de sazonalidade nos dados.

Este é um dos projetos do currículo de *Data Analysis with Python* do **freeCodeCamp**.

---
## 📜 Funcionalidades

O script realiza as seguintes tarefas principais:

1.  **Carregamento e Limpeza de Dados:**
    * Lê os dados do arquivo `fcc-forum-pageviews.csv`.
    * Interpreta a coluna **`date`** como data e a define como o índice do DataFrame.
    * Limpa os dados filtrando os dias em que as visualizações de página estavam nos 2.5% inferiores ou nos 2.5% superiores do conjunto de dados, removendo outliers.

2.  **Gráfico de Linha (`line_plot.png`):**
    * Cria um gráfico de linha que mostra o número de visualizações de página diárias ao longo de todo o período, permitindo a visualização da tendência geral.

3.  **Gráfico de Barras (`bar_plot.png`):**
    * Gera um gráfico de barras mostrando a média diária de visualizações de página para cada mês, agrupadas por ano. É ideal para comparar o crescimento anual.

4.  **Box Plots (`box_plot.png`):**
    * Cria dois box plots lado a lado para analisar a distribuição dos dados:
        * **Por Ano (Tendência):** Mostra como a distribuição das visualizações de página mudou ao longo dos anos.
        * **Por Mês (Sazonalidade):** Mostra a distribuição de visualizações para cada mês, revelando padrões sazonais (por exemplo, meses com mais ou menos tráfego).

---
## 🔧 Pré-requisitos

Para executar este script, você precisa ter o Python instalado, juntamente com as seguintes bibliotecas:

* pandas
* matplotlib
* seaborn
* numpy

Você pode instalar todas as dependências com um único comando:
```bash
pip install pandas matplotlib seaborn numpy
```

---
## 🚀 Como Executar

1.  Certifique-se de que os seguintes arquivos estão na mesma pasta:
    * `time_series_visualizer.py` (este código)
    * `fcc-forum-pageviews.csv` (o conjunto de dados)
    * `main.py` (o script executor do freeCodeCamp)
    * `test_module.py` (os testes do projeto)

2.  Abra o terminal na pasta do projeto e execute o script principal:
    ```bash
    python main.py
    ```
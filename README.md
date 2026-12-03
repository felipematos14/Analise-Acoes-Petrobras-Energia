# Análise de Ações da Petrobras e do Setor de Energia

Projeto de análise de séries temporais com Python. Ele compara o desempenho das ações da Petrobras com o de outras empresas do setor de energia entre **março de 2021 e março de 2022**.

## Empresas analisadas

- Petrobras
- Aeris Energy
- Alupar
- AES Brasil
- Cemig
- Cesp

## O que foi feito

- Leitura e preparação da base de dados, com a coluna `Data` como índice da série temporal
- Verificação do tamanho da base e de valores nulos
- Média, valor máximo e valor mínimo das ações da Petrobras
- Média de cada empresa e identificação das que têm maior e menor média
- Variação percentual da Petrobras no período
- Valorização percentual de todas as empresas, em ranking
- Normalização dos preços em base 100 para comparar a evolução das empresas a partir de um ponto de partida comum
- Gráficos de barras (valorização) e de linhas (evolução em base 100)

## Tecnologias

- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Jupyter Notebook / Google Colab

## Arquivos

| Arquivo | Descrição |
|---|---|
| `Analise_Acoes_Petrobras_Setor_Energia.ipynb` | Notebook com toda a análise |
| `Dados_Empresas_Energia.xlsx` | Base de dados com os preços das ações |

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/felipematos14/Analise-Acoes-Petrobras-Energia.git
   ```
2. Abra o notebook no Jupyter ou no Google Colab.
3. Mantenha a planilha `Dados_Empresas_Energia.xlsx` na mesma pasta do notebook e execute as células em ordem.

## Observação

Projeto desenvolvido para fins de estudo e treinamento em análise de dados.

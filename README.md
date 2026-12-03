# Análise Exploratória de Pedidos — NovaMart

## Identificação
- **Título:** Análise Exploratória de Pedidos — NovaMart
- **Autor(a):** [Seu Nome Completo]
- **Turma:** [Sua Turma]
- **Data:** 03/12/2026

## Objetivo
Realizar uma análise exploratória descritiva da base fictícia `pedidos_novamart.csv` (20.000 pedidos concluídos e entregues da loja virtual **NovaMart**) para apresentar ao gestor Ricardo respostas claras e objetivas sobre o valor das compras, o tamanho dos pedidos, o perfil etário registrado, o prazo efetivo de entrega, a cobrança de frete e as notas de satisfação dos clientes.

## Estrutura do Repositório
- `analise_novamart.ipynb`: Notebook Jupyter executado do início ao fim, contendo códigos em Python, saídas estatísticas, gráficos e explicações em Markdown.
- `pedidos_novamart.csv`: Base de dados utilizada na análise.
- `README.md`: Documentação do projeto e instruções de execução.

## Bibliotecas Utilizadas
- **Python 3**
- `pandas` — leitura do arquivo CSV (`pd.read_csv()`) e análises descritivas (`info()`, `describe()`).
- `seaborn` — construção dos histogramas (`sns.histplot()`) e boxplots (`sns.boxplot()`).
- `matplotlib` — configuração de títulos, rótulos dos eixos e exibição dos gráficos (`matplotlib.pyplot`).

## Instruções para Executar o Trabalho
1. Clone este repositório (ou baixe os arquivos mantendo `analise_novamart.ipynb` e `pedidos_novamart.csv` na mesma pasta):
   ```bash
   git clone <URL_DO_SEU_REPOSITORIO>
   cd <NOME_DA_PASTA>
   ```
2. Instale as bibliotecas necessárias (caso ainda não estejam instaladas):
   ```bash
   pip install pandas seaborn matplotlib jupyter
   ```
3. Abra o notebook no **Jupyter Notebook**, **JupyterLab** ou **VS Code**:
   ```bash
   jupyter notebook analise_novamart.ipynb
   ```
4. Caso deseje reexecutar do zero, utilize a opção **Restart Kernel and Run All Cells** (Reiniciar o kernel e executar todas as células). O arquivo `pedidos_novamart.csv` é carregado automaticamente por caminho relativo.

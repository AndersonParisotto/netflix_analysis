## Netflix Strategic Content Analysis: De Dados a Decisões
Este projeto realiza uma imersão analítica no catálogo da Netflix (+8.800 títulos), utilizando Python para transformar dados brutos em insights estratégicos. O foco foi identificar padrões de crescimento, saturação de nichos e a transição da plataforma para um modelo focado em retenção via séries.

# Destaques Tecnológicos & Soluções
Data Wrangling Avançado: Tratamento de inconsistências e normalização de colunas complexas (como listed_in), transformando strings múltiplas em entradas atômicas via explode().

Séries Temporais: Conversão e manipulação de objetos datetime para mapear o ritmo de adição de conteúdo, corrigindo distorções de anos de lançamento vs. anos de inclusão.

Análise de Mix de Produto: Desenvolvimento de métricas para comparar o ciclo de vida e a densidade de gêneros entre Filmes e Séries.

# Insights Estratégicos (Business Intelligence)
Pivot de Retenção: Identificamos que, apesar dos Filmes comporem ~70% do catálogo, há um crescimento sustentado em TV Shows, sugerindo uma estratégia de longo prazo para reduzir o churn (cancelamento).

Mapeamento de Produção Regional: EUA e Índia lideram, mas a análise revela mercados emergentes com alto potencial de exportação global.

Saturação de Gêneros: Dramas e Documentários dominam o inventário. Oportunidades residem em nichos de alta fidelidade como Sci-Fi e Animações Internacionais.

# Stack Técnica
Linguagem: Python 3.x

Bibliotecas: Pandas (ETL), Matplotlib & Seaborn (Dataviz), Numpy (Cálculos Vetoriais).

Ambiente: Jupyter Notebook / VS Code.

# Dashboard de Insights
Aqui você pode inserir o código do seu gráfico de decisão ou uma captura de tela:

Nota: O dashboard consolidado (Mix de Produto, Timeline, Gêneros e Países) está disponível no notebook principal.

# Como Executar
1. Clone o repositório.
2. Certifique-se de ter o arquivo `netflix_titles.csv` na pasta raiz.
3. Instale as dependências: `pip install -r requirements.txt`.
4. Execute o arquivo `.ipynb` para visualizar as análises em tempo real.
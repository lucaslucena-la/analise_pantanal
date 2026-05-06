# Análise Exploratória de Dados Ambientais do Pantanal

## Sobre o Projeto

Este projeto tem como objetivo realizar uma Análise Exploratória de Dados (EDA - Exploratory Data Analysis) utilizando um pequeno conjunto de dados ambientais do Pantanal.

Durante o desenvolvimento foram aplicadas etapas fundamentais de um fluxo de trabalho em Ciência de Dados, incluindo:

- leitura e inspeção dos dados;
- tratamento de valores ausentes;
- conversão de tipos de dados;
- cálculo de estatísticas descritivas;
- geração de visualizações gráficas;
- análise de correlação entre variáveis.

O projeto foi desenvolvido utilizando Python e Jupyter Notebook (`.ipynb`), com foco em organização, clareza do código e boas práticas de análise de dados.

---

# Dataset

O conjunto de dados contém informações ambientais coletadas ao longo de alguns dias, incluindo:

| Coluna | Descrição |
|---|---|
| `data` | Data da coleta |
| `temperatura_c` | Temperatura em graus Celsius |
| `nivel_rio_m` | Nível do rio em metros |
| `ndvi` | Índice de Vegetação por Diferença Normalizada |

---

# Objetivos da Análise

A análise busca:

- compreender o comportamento das variáveis ambientais;
- identificar possíveis padrões temporais;
- tratar inconsistências e dados ausentes;
- explorar relações entre as variáveis do dataset;
- apresentar os resultados de forma visual e interpretável.

---

# Tecnologias Utilizadas

As seguintes tecnologias e bibliotecas foram utilizadas no projeto:

- **Python 3**
- **Pandas** → manipulação e análise de dados;
- **Matplotlib** → criação de gráficos;
- **Seaborn** → visualizações estatísticas;
- **Jupyter Notebook** → desenvolvimento interativo do EDA.

---

# Estrutura do Projeto

```text
Dados-pantanal/
│
├── dados_pantanal.csv  
├── analise_pantanal.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

# Etapas Desenvolvidas

## 1. Leitura e Inspeção dos Dados

Foi realizada a importação do dataset CSV utilizando a biblioteca Pandas.

Também foram feitas verificações iniciais como:

- estrutura do dataset;
- tipos das colunas;
- quantidade de linhas e colunas;
- identificação de valores ausentes.

---

## 2. Tratamento de Dados

Os dados continham valores ausentes em algumas colunas.

Para evitar perda de informações, foi utilizada a técnica de preenchimento pela média (`mean imputation`) nas variáveis numéricas.

Além disso:
- as colunas numéricas foram convertidas corretamente;
- a coluna de data foi transformada para o tipo `datetime`.

---

## 3. Estatísticas Descritivas

Foram calculadas métricas básicas como:

- média;
- desvio padrão;
- valores mínimos e máximos;
- distribuição das variáveis.

---

## 4. Visualizações Gráficas

Foram desenvolvidos gráficos para acompanhar:

- evolução da temperatura;
- comportamento do nível do rio;
- evolução do NDVI;
- correlação entre variáveis.

Os gráficos ajudam na interpretação visual dos dados e permitem identificar padrões e relações entre as variáveis ambientais.

---

## 5. Correlação entre Variáveis

Foi utilizado um heatmap de correlação para analisar o grau de relacionamento entre as variáveis numéricas.

A análise mostrou correlações positivas entre:
- temperatura;
- nível do rio;
- NDVI.

---

# Como Executar o Projeto

## 1. Clone o repositório

```bash
git clone <url-do-repositorio>
```

---

## 2. Acesse a pasta do projeto

```bash
cd Dados-pantanal
```

---

## 3. Crie uma máquina virtual (venv)

```bash
python -m venv venv
```

---

## 4. Ative a venv

### Linux/Mac

```bash
source venv/bin/activate
```

### Windows

```bash
venv\Scripts\activate
```

---

## 5. Instale as dependências

```bash
pip install -r requirements.txt
```

---

## 6. Execute o Jupyter Notebook

```bash
jupyter notebook
```

Abra o arquivo:

```text
analise_pantanal.ipynb
```

---

# Dependências do Projeto

Arquivo `requirements.txt`:

```txt
pandas
matplotlib
seaborn
jupyter
```

---

# Principais Decisões Técnicas

Algumas decisões adotadas durante o desenvolvimento:

- utilização do Pandas para manipulação tabular;
- tratamento de valores ausentes utilizando média das variáveis;
- utilização do Seaborn para visualizações estatísticas;
- organização do projeto em formato de notebook para facilitar interpretação e apresentação do EDA;
- separação do dataset em arquivo CSV externo para melhor organização do projeto.

---

# Resultados Obtidos

A análise permitiu observar:

- pequenas variações de temperatura ao longo do período;
- crescimento gradual do nível do rio;
- comportamento relativamente estável do NDVI;
- correlação positiva entre as variáveis ambientais analisadas.

---

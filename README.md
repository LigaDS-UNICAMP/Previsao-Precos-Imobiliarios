# 🏠 Evolução e Previsão de Preços Imobiliários

![LigaDS](https://img.shields.io/badge/LigaDS-UNICAMP-f4c542?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Regression-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=flat-square)

> Análise exploratória de mais de 20 anos de transações imobiliárias em Connecticut (EUA), modelagem preditiva de preços de venda e aplicação interativa desenvolvida em Streamlit pela Liga de Data Science da UNICAMP.

---

## 📌 Contexto e Objetivo
O mercado imobiliário movimenta uma parcela expressiva da economia e possui múltiplas variáveis que impactam a formação de preços. Este projeto utiliza dados históricos de vendas imobiliárias (2001–2022) para identificar padrões temporais, diferenças regionais e fatores determinantes na precificação de imóveis, culminando em modelos de regressão e um simulador interativo para apoiar compradores, vendedores e investidores.

### ❓ Perguntas Norteadoras / Hipóteses
1. Como os preços médios e o volume de transações imobiliárias evoluíram ao longo das últimas duas décadas?
2. Quais tipos de propriedade e regiões concentram os maiores valores de venda?
3. Qual é a relação entre o valor avaliado (*Assessed Value*) e o valor real de venda (*Sale Amount*)?
4. Quais algoritmos de regressão oferecem a melhor precisão (menor MAE e RMSE) para estimar o preço de um imóvel?

---

## 🛠️ Stack e Ferramentas
* **Linguagem:** Python
* **Manipulação e Análise:** Pandas, NumPy
* **Visualização:** Matplotlib, Seaborn
* **Modelagem Preditiva:** Scikit-learn (`LinearRegression`, `Ridge`, `DecisionTreeRegressor`, `RandomForestRegressor`)
* **Aplicação Interativa:** Streamlit
* **Ingestão de Dados:** KaggleHub

---

## 🗂️ Base de Dados
* **Fonte:** [Real Estate Sales 2001–2022 (Kaggle)](https://www.kaggle.com/datasets/omniamahmoudsaeed/real-estate-sales-2001-2022)
* **Escopo:** Transações imobiliárias registradas no estado de Connecticut, EUA (2001–2022).
* **Como obter:** O download é realizado **automaticamente** via `kagglehub` ao executar a aplicação (`src/app.py`). Certifique-se de ter suas credenciais do Kaggle configuradas no ambiente local caso a base exija autenticação.

---

## 🚀 Desenvolvimento (Sprints do Backlog)

### 🔹 Sprint 1 — Tratamento e Análise Exploratória (EDA)
* Remoção de registros duplicados e transações com valores zerados ou negativos (`Sale Amount` e `Assessed Value`).
* Tratamento de valores extremos (*outliers*), filtrando o percentil 99 (`p99`) do valor de venda.
* Padronização dos nomes das colunas e extração de variáveis temporais (`Year` e `Month` a partir de `Date Recorded`).
* Análise de distribuições, matriz de correlação, ranking de cidades e comparação por tipo residencial.

### 🔹 Sprint 2 — Modelagem Preditiva
* Codificação de variáveis categóricas com `OrdinalEncoder` (com tratamento para categorias desconhecidas).
* Divisão da base em **75% treino e 25% teste** (`random_state=42`).
* Treinamento e comparação de 4 modelos de regressão: **Decision Tree**, **Random Forest**, **Linear Regression** e **Ridge Regression**, avaliados por **MAE**, **RMSE** e **R²**.

### 🔹 Sprint 3 — Refinamento e Entrega Final
* Consolidação da análise e construção do dashboard multipáginas em Streamlit (`Visão Geral`, `Exploração (EDA)`, `Evolução Temporal`, `Modelos ML` e `Simulador`).
* Documentação e entrega do repositório padronizado da Liga.

---

## 📈 Principais Resultados e Insights

### Visualizações do Projeto
*(Adicione aqui na pasta `images/` até 2 capturas de tela do dashboard Streamlit ou dos gráficos principais gerados no notebook)*

### 💡 Principais Descobertas (Key Insights)
* **Dinâmica Temporal:** O acompanhamento histórico de 2001 a 2022 evidencia ciclos claros de valorização e retração tanto no volume de vendas quanto no ticket médio, especialmente no segmento dominante de imóveis unifamiliares (*Single Family*).
* **Disparidade Geográfica e Tipológica:** Existe forte concentração de valor em municípios específicos e variação expressiva nas medianas de preço conforme o tipo de propriedade residencial.
* **Desempenho Preditivo:** Os modelos baseados em árvores (`Random Forest` e `Decision Tree` com `max_depth=10`) capturam melhor as não-linearidades entre localização, tipo de imóvel e valor avaliado em comparação aos modelos lineares (`Linear Regression` e `Ridge`).

---

## 📂 Estrutura do Repositório

```text
previsao-precos-imobiliarios/
├── images/             # Capturas de tela do app e gráficos principais
├── notebooks/          # Notebook de análise exploratória e testes de modelagem
├── src/                # Aplicação interativa em Streamlit (app.py)
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ▶️ Como Executar Localmente

1. **Clone o repositório:**
```bash
git clone [https://github.com/LigaDS-UNICAMP/previsao-precos-imobiliarios.git](https://github.com/LigaDS-UNICAMP/previsao-precos-imobiliarios.git)
cd previsao-precos-imobiliarios
```

2. **Crie um ambiente virtual e instale as dependências:**
```bash
python -m venv venv
source venv/bin/activate  # No Windows: venv\Scripts\activate
pip install -r requirements.txt
```

3. **Execute a aplicação Streamlit:**
```bash
streamlit run src/app.py
```

---

## 👥 Equipe Responsável
* **João Fernando Imune** — *Project Owner / Desenvolvimento* · [GitHub](https://github.com/LigaDS-UNICAMP)
* **Liga de Ciência de Dados (UNICAMP)** — *Gestão & Revisão Técnica*

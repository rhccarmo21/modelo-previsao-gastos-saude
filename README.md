# Public Health Expenditure Forecasting

## Project overview

Forecasting Brazilian public health spending.

## Research or development question

How accurately can future expenditure be predicted from historical and socioeconomic variables?

## Objectives and proposed methodology

Compare chronological forecasting baselines with inflation-adjusted targets and leakage controls.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.

# 🧠 Modelo de Previsão de Gastos com Saúde Pública  
Desenvolvimento de modelos de **machine learning** para prever **gastos futuros em saúde pública** com base em dados históricos e variáveis socioeconômicas. Este projeto visa apoiar a alocação eficiente de recursos e o planejamento de políticas públicas.

---

## 🎯 Objetivo  
- 📊 Prever os gastos futuros com saúde em diferentes esferas (federal, estadual, municipal);  
- 🧩 Avaliar os principais fatores que influenciam os custos públicos na área da saúde;  
- 🗺️ Apoiar gestores públicos na **tomada de decisões baseadas em dados**.

---

## 🧰 Tecnologias e Ferramentas  
- 🐍 Python (Scikit-learn, Pandas, NumPy, XGBoost, LightGBM)  
- 📈 Jupyter Notebooks  
- 📊 Matplotlib, Seaborn, Plotly  
- 🤖 Modelagem Preditiva (regressão, ARIMA, LSTM – conforme experimentação)  
- 🗃️ Git e GitHub  
- 🏥 Dados do SIOPS, DATASUS, IBGE  

---

## 📁 Estrutura do Projeto modelo-previsao-gastos-saude/

├── data/ # Dados brutos e processados

├── notebooks/ # Jupyter Notebooks com análises e modelos

├── src/ # Scripts de modelagem, métricas e pipelines

├── preprocessing/ # Limpeza e transformação de dados

├── outputs/ # Resultados, gráficos e previsões

├── analise/ # Interpretação dos modelos e recomendações

├── docs/ # Documentação técnica

├── tests/ # Testes automatizados dos scripts

├── README.md # Este arquivo

├── requirements.txt # Dependências do projeto

├── .gitignore # Arquivos ignorados pelo Git

└── LICENSE # Licença do projeto



---

## 📊 Fontes de Dados  
- 💼 SIOPS – Sistema de Informações sobre Orçamentos Públicos em Saúde  
- 🏥 DATASUS – Departamento de Informática do SUS  
- 🌍 IBGE – Indicadores socioeconômicos  
- 📄 Portal da Transparência  

---

## 🔍 Possíveis Perguntas de Pesquisa  
- 📉 É possível prever os gastos com saúde nos próximos 5 anos por município?  
- 🧮 Quais variáveis mais impactam os gastos públicos com saúde?  
- 📊 Como diferentes modelos de machine learning se comparam em termos de precisão?  
- 💡 É viável construir alertas de subfinanciamento antecipado com base nos dados históricos?

---

## 📌 Status do Projeto  
🟢 Em desenvolvimento

---

## 📄 Licença  
Este projeto está licenciado sob os termos da **MIT License**.

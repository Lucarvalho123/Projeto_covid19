# 📊 Análise Exploratória da COVID-19 — Projeto Final de Analista de Dados

Este projeto é o trabalho final do curso de **Analista de Dados**, onde aplicamos todas as etapas fundamentais de um processo profissional de análise de dados em um conjunto público da COVID-19.

---

## 🚀 Etapas do Projeto

### 1️⃣ Seleção dos Dados
- **Fonte:** Google BigQuery — `bigquery-public-data.covid19_jhu_csse`
- **Dados:** Casos confirmados, mortes e recuperados da COVID-19 no mundo.
- **Critérios atendidos:**
  - 3 tabelas utilizadas (casos, mortes e recuperados)  
  - 1 tabela com informação de data  
  - Mais de 5 colunas e mais de 100 linhas em cada tabela  

---

### 2️⃣ Tratamento e Preparação
- Padronização de datas no formato `YYYY-MM-DD`  
- Exclusão de valores ausentes e inconsistências  
- Criação de novas colunas derivadas:  
  - `active_cases` = casos confirmados - mortes - recuperados  
  - `mortality_rate` = mortes / casos * 100  

---

### 3️⃣ Análise Exploratória
Foram realizadas **5 análises principais**:
1. Evolução temporal global dos casos de COVID-19  
2. Top 10 países com mais casos confirmados  
3. Top 10 países com mais mortes registradas  
4. Taxa de mortalidade (%) por país  
5. Casos ativos no Brasil ao longo do tempo  

---

### 4️⃣ Visualização de Dados
- Gráficos no **Python** (Matplotlib + Seaborn)  
- Dashboard interativo no **Looker Studio**  

🔗 [Clique aqui para acessar o dashboard interativo](https://lookerstudio.google.com/reporting/0f09e320-811c-45a2-b6b5-f8671f076054)

---

## 📂 Estrutura do Repositório
- `notebook_covid.ipynb` → Notebook com toda a análise em Python  
- `df_covid_clean.csv` → Dataset tratado e consolidado  
- `relatorio_covid.pdf` → Relatório final com gráficos e insights  
 

---

## 📌 Principais Insights
- O número de casos cresceu exponencialmente nos primeiros meses da pandemia.  
- Estados Unidos e Brasil aparecem entre os países mais impactados.  
- A taxa de mortalidade varia significativamente entre os países.  
- O Brasil apresentou picos altos de casos ativos em diferentes ondas da pandemia.  

---

## 👩‍💻 Autora
Projeto desenvolvido por **Luana Carvalho**.

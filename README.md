# Yu Cyuan (Ian) Huang | Data Analytics & Quantitative Finance Portfolio

**Dual M.S. in Data Analytics (Kansas State University, 2026) & Finance (2026)**  
Based in the United States | Targeting full-time **Data Analyst, Financial Data Analyst, BI Analyst, and Quantitative Analyst** roles (open to relocation & remote).

I build end-to-end analytical workflows—from automated data collection and SQL/Python/R modeling to live dashboards and quantitative backtesting—to translate messy data into measurable business and risk decisions.

[LinkedIn](https://www.linkedin.com/in/ian-ychuang) | [Live BI App (Streamlit)](https://ianhuang-6f3juvgsad4euj6yrtdhwd.streamlit.app/) | [Selected Walkthroughs (YouTube)](https://youtu.be/Kf_emwlx4wM)

---

## Portfolio At a Glance

| Project | Focus Area | Core Stack | Key Outcome / Deliverable | Links |
|---|---|---|---|---|
| **Customer Analytics & Loyalty Prediction** | Predictive ML & Marketing | Python, Scikit-learn, PCA, Pandas | **0.87 AUC** classification + ticket forecasting regression | [Code](./Customer_Loyalty_Segmentation_Analysis.ipynb) / [Video 1](https://youtu.be/Kf_emwlx4wM) / [Video 2](https://youtu.be/LoTIQKyX3j4) |
| **Quantitative ETF Investment Strategy** *(Master's Thesis)* | Quant Finance & Backtesting | R, Financial Econometrics | 15-year Shiller P/E (CAPE) + MA backtest; reduced drawdowns vs. Buy & Hold | [R Script](./CAPE_Strategy_Backtest.R) |
| **AI-Driven Financial Analytics** | Retail Banking & Quant | R (`caret`, `randomForest`, `arules`) | **96.8% accuracy** loan lead scoring; ETF 0050 & co-movement mining | [R Script](./financial_analytics_portfolio.R) |
| **Large-Scale NLP Text-Dictionary Pipeline** *(KSU GRA)* | Data Engineering & NLP | Python, Apify | Automated scraping & 77-dimension dictionary output split (Excel/CSV) | Private Research Summary |
| **ETC Performance Dashboard** | Executive BI & Deployment | Python, Streamlit, Pandas, Matplotlib | 24/7 cloud-hosted Profit vs. Target BI portal with Excel upload | [Live App](https://ianhuang-6f3juvgsad4euj6yrtdhwd.streamlit.app/) |
| **Apple’s Supply Chain Financials** | Financial BI | Tableau, TEJ PRO | 10-year (2015–2025) R&D vs. margin benchmarking (top 10 suppliers) | [Presentation](https://drive.google.com/file/d/1eUzjueuxgocu1TWLkGPGZwIs5b5YPpoK/view?usp=drive_link) |
| **DineWatchdog** | NLP & Sentiment | Python, NLTK | Automated LA restaurant review pipeline uncovering service pain points | [Notebook](./DineWatchdog_NLP_Sentiment_Analysis.ipynb) |
| **Air Travel Safety** | Risk & Data Storytelling | Tableau, NTSB Data | 14-year aviation incident risk mapping for insurance & travel | [Presentation](https://drive.google.com/file/d/1dhq0pZVqylfm_sR_7xjjoOyX2DNwSWOn/view?usp=drive_link) |

---

## Featured Projects

<a id="customer-analytics"></a>
### 1. Customer Analytics & Loyalty Prediction (Machine Learning)
[Jupyter Notebook](./Customer_Loyalty_Segmentation_Analysis.ipynb) | [Walkthrough Part 1: EDA & BI](https://youtu.be/Kf_emwlx4wM) | [Walkthrough Part 2: ML & PCA](https://youtu.be/LoTIQKyX3j4)

* **Business Problem:** Identify high-value customer tiers (*Premier* vs. *Insider*) and forecast ticket consumption to allocate marketing spend more effectively.
* **Approach:** Applied **Principal Component Analysis (PCA)** to reduce feature noise and built supervised **Classification** (Logistic Regression, Random Forest) and **Regression** pipelines in Python, paired with behavioral segmentation across demographics and engagement frequency.
* **Impact & Insight:** Achieved **0.87 AUC** on loyalty classification and showed that *Premier* members respond significantly more strongly to mobile and email campaigns—providing a clear targeting playbook for retention teams. Recorded a two-part video walkthrough explaining both technical tradeoffs and business takeaways.
* **Stack:** Python, Scikit-learn, Pandas, Matplotlib, PCA

---

<a id="quantitative-etf"></a>
### 2. Quantitative ETF Investment Strategy (Master's Thesis)
[R Script](./CAPE_Strategy_Backtest.R)

* **Business Problem:** Evaluate whether systematic valuation-timing rules can reduce downside risk compared to passive Buy-and-Hold investing in Taiwan equity ETFs.
* **Approach:** Built an **R-based backtesting framework** spanning **15 years** (covering both the 2008 Global Financial Crisis and COVID-19). Calculated inflation-adjusted **Shiller P/E (CAPE) Ratios** for TAIEX and Taiwan 50 (`0050`) and engineered moving-average crossover signals (`MA4`, `MA8`, `MA12`).
* **Impact & Insight:** Evaluated strategies using **Sharpe Ratio** and **Maximum Drawdown**. The **CAPE-MA12** strategy outperformed Buy-and-Hold in large-cap ETF (`0050`) allocation by filtering market noise and curtailing drawdowns during severe downturns.
* **Stack:** R, Quantitative Backtesting, Financial Econometrics, Performance Analytics (`Sharpe Ratio`, `Maximum Drawdown`)

---

<a id="financial-analytics"></a>
### 3. AI-Driven Financial Analytics: Retail Banking & Quant Trading
[R Script](./financial_analytics_portfolio.R)

* **Business Problem:** Apply statistical learning across three practical finance workflows—consumer loan targeting, ETF directional forecasting, and equity co-movement discovery.
* **Approach & Results:**
  * **Retail Banking Lead Scoring:** Trained and compared **KNN, LDA, and QDA** classifiers to predict personal loan acceptance, reaching **96.8% accuracy** for marketing prioritization.
  * **Quantitative Trading Signals:** Built a **Random Forest** ensemble forecasting Taiwan 50 ETF (`0050`) price trends using technical indicators (`MACD`, Bias Ratio).
  * **Portfolio Co-Movement Mining:** Applied the **Apriori Algorithm** to uncover association rules across Taiwanese equities to inform diversification decisions.
* **Stack:** R (`caret`, `randomForest`, `arules`, `MASS`, `ggplot2`)

---

<a id="gra-nlp-pipeline"></a>
### 4. Large-Scale NLP & Text-Dictionary Pipeline (KSU Graduate Research Assistantship)
*Academic research project at Kansas State University — raw data and internal scripts are omitted for confidentiality.*

* **Scope:** Supported faculty research by scraping large-scale Twitter data via Python and Apify, cleaning multi-source datasets, and processing **77 dictionary dimensions** for quantitative text analysis.
* **Engineering Highlight:** Structured final deliverables into a scalable split architecture separating analytical summary workbooks (`Excel`) from raw master datasets (`CSV`) to maintain performance and downstream usability.
* **Stack:** Python, Pandas, Apify, Text Processing

---

<a id="etc-dashboard"></a>
### 5. ETC Performance Dashboard: Cloud BI & Goal Tracking System
[Launch Live Streamlit App](https://ianhuang-6f3juvgsad4euj6yrtdhwd.streamlit.app/)

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://ianhuang-6f3juvgsad4euj6yrtdhwd.streamlit.app/)

* **Business Problem:** Answer a recurring executive question—*"Are projects hitting target profit margins?"*—without manual spreadsheet reconciliation.
* **Solution & Architecture:** Designed and deployed a 24/7 **Streamlit Cloud** BI web app featuring three modules:
  1. **Business Overview:** Company context and executive summary view.
  2. **Department Analytics:** Dynamic **Department → Manager → Project** drill-down filtering, Average Monthly Profit & Net Margin KPIs, and color-coded Green/Red Profit vs. Target alert zones (`matplotlib` area shading).
  3. **File Manager (Plug-and-Play Refresh):** Upload standardized `ETC_Standard_Data_v2.xlsx` templates (with user-defined `Target_Profit` fields) to refresh analytics instantly.
* **Cross-Functional Collaboration:** Built during KSU graduate coursework in collaboration with a non-technical MBA teammate—translating financial goals into intuitive self-serve dashboards.
* **Stack:** Python 3, Streamlit, Pandas, NumPy, Matplotlib, Streamlit Cloud, Excel

---

<a id="apple-supply-chain"></a>
### 6. Apple’s Supply Chain: Financial Performance Analysis
[Watch Presentation Video](https://drive.google.com/file/d/1eUzjueuxgocu1TWLkGPGZwIs5b5YPpoK/view?usp=drive_link)

![Apple Supply Chain Dashboard](./apple_supply_chain.png)

* **Scope:** Evaluated **10 years (2015–2025)** of financial health and competitiveness across Apple’s top 10 Taiwanese suppliers (including TSMC and Foxconn) using the **TEJ PRO** database.
* **Key Insights:** Quantified the relationship between R&D investment intensity and net profit margins, establishing an executive benchmarking dashboard tracking **Revenue, EPS, and Asset Efficiency** across the semiconductor supply chain.
* **Stack:** Tableau, TEJ PRO, Financial Ratio Analysis

---

<a id="dinewatchdog"></a>
### 7. DineWatchdog: NLP-Driven Restaurant Review Analytics
[Jupyter Notebook](./DineWatchdog_NLP_Sentiment_Analysis.ipynb)

* **Scope:** Built an end-to-end NLP workflow scraping and analyzing Los Angeles restaurant reviews to surface operational gaps hidden behind star ratings.
* **Pipeline:** Implemented automated web scraping, tokenization, lemmatization, POS tagging, and sentiment classification to pinpoint recurring drivers of negative feedback such as **wait times** and **staff attitude**.
* **Stack:** Python, NLTK, Web Scraping, Sentiment Analysis

---

<a id="air-safety"></a>
### 8. Air Travel Safety: Risk Assessment & Data Storytelling
[Watch Presentation Video](https://drive.google.com/file/d/1dhq0pZVqylfm_sR_7xjjoOyX2DNwSWOn/view?usp=drive_link)

![Air Travel Safety Dashboard](./air_safety_dashboard.png)

* **Scope:** Transformed **14 years of NTSB aviation incident data** into an executive data story oriented toward **insurance risk assessment** and **tourism development**.
* **Key Insights:** Mapped geographic incident density to highlight regional risk clusters and support corporate travel safety planning.
* **Stack:** Tableau, Geographic Visualization, Data Storytelling

---

## Technical Skills

* **Languages & Querying:** Python, R, SQL
* **Analytics & Machine Learning:** Pandas, NumPy, Scikit-learn, NLTK, PCA, Random Forest, Logistic Regression, `caret`, `randomForest`, `arules`, `MASS`, `tidytext`, `tidyverse`, `sqldf`
* **BI, Deployment & Data Collection:** Tableau, Streamlit Cloud, Matplotlib, Seaborn, `ggplot2`, Microsoft Excel, Apify, Git / GitHub
* **Finance & Domain Expertise:** Quantitative Backtesting, Financial Modeling & Ratios, Shiller P/E (CAPE), Risk Metrics (Sharpe Ratio, Maximum Drawdown), Supply Chain BI, TEJ PRO

---

## Education & Contact

* **M.S. in Data Analytics** — Kansas State University (2026)
* **M.S. in Finance** — Taiwan (2026)

Connect with me on [LinkedIn](https://www.linkedin.com/in/ian-ychuang) to discuss Data Analyst, Financial Data Analyst, or BI/Quantitative opportunities in the U.S.

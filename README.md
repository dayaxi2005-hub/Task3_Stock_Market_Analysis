<div align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python Badge"/>
  <img src="https://img.shields.io/badge/Seaborn-4C4C4C?style=for-the-badge&logo=seaborn&logoColor=white" alt="Seaborn Badge"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas Badge"/>
  <img src="https://img.shields.io/badge/Finance-064e3b?style=for-the-badge&logo=cashapp&logoColor=white" alt="Finance Badge"/>
</div>

<br>

# 📈 Tech Stock Market EDA & Volatility Tracking

> **A robust Exploratory Data Analysis (EDA) pipeline analyzing trading liquidity, volatility clusters, and asset collinearity across big tech equities.**

## 📖 Project Overview
Before advanced deep learning algorithms (such as LSTMs or Transformers) can predict equity price-action, a Financial Analyst must exhaustively profile the underlying asset. 

This repository houses a comprehensive programmatic EDA specifically analyzing the day-to-day trading properties of four major technology stocks: **Apple (AAPL), Microsoft (MSFT), Netflix (NFLX), and Google (GOOG)** across identical time windows. 

---

## 🚀 Key Technical Achievements
- **Pristine Profiling Automation**: Implemented `ydata-profiling` logic to instantly generate zero-touch HTML reports flagging null structures and extreme variance.
- **Multivariate Correlation Matrix**: Rendered deep Pearson correlation heatmaps which mathematically proved the **Extreme Inverse Collinearity** characteristic (-0.89) between absolute share price ceilings and retail transactional volume (`Volume` vs `Close`). 
- **Financial Restructuring & Pivoting**: Transitioned traditional "Long" flat-file data into multi-dimensional "Wide" matrices where `Dates` act as the index and `Tickers` sit as columns—a strict necessity before any multi-asset machine learning framework can act upon the data.
- **Volatility Mapping via IQR**: Leveraged advanced categorical box-plotting to isolate pure asset instability. The pipeline successfully flags NFLX as the single most structurally volatile asset within the designated timeframe.

---

## 📁 Repository Structure
```text
├── 📄 Task3_Stock_Market_Analysis.ipynb    # Core EDA & Visualization Notebook
├── 📄 StockMarketReport.pdf                # Executive Level Final Slide Deck
├── 📄 stock-market (Finance Analyst).pdf   # Detailed Walkthrough Document
├── 📄 Task3_Stock_Market_PPT.html          # Interactive Web Presentation
└── 📄 apples.csv                           # Historical Ticker Database
```

## 🛠️ Tech Stack & Methods
* **Language:** Python
* **Data Manipulation & Transforms:** `pandas` (Pivots, Aggregations), `numpy`
* **Automated Reporting:** `ydata-profiling` 
* **Distribution Visualization:** `matplotlib`, `seaborn`

## 💵 Strategic Value
This repository proves the **Liquidity Hypothesis** programmatically. It serves as "Step Zero" for institutional deployment. By confirming structural data integrity (Zero Nulls, uniform time horizons across all 4 specific tickers), this clean asset matrix `wide_df` can now be immediately injected into neural networks for swing-trading signal generation.

## ⚙️ How to Run
1. Clone the repository locally.
2. Initialize virtual environment:
   `pip install pandas==2.1.0 numpy==1.25.0 matplotlib==3.7.0 seaborn==0.12.0 ydata-profiling==4.5.1`
3. Execute the Jupyter notebook sequentially.

---
*Authored by Finance Analyst as a Demonstration of Advanced Market Modeling.*

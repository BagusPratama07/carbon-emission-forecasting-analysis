# Global Carbon Emission Forecasting (ARIMA)

Time series analysis and ARIMA-based forecasting of global carbon emission
trends using Python.

---

## 📌 Project Overview

This project analyzes historical carbon emission data and builds time-series forecasting models to project future emission trends. The main objective is to understand emission patterns, validate statistical assumptions, and generate interpretable forecasts that can support environmental and policy-related insights.

This repository represents a **personal portfolio version** derived from a collaborative bootcamp final project. All analysis, modeling, and interpretations showcased here reflect **my individual contribution**.

---

## 🎯 Objectives

- Explore and understand global carbon emission data
- Perform data quality checks and preprocessing
- Conduct statistical analysis to validate time-series assumptions
- Build ARIMA-based forecasting models
- Generate reproducible and interpretable forecast outputs

---

## 🧑‍💻 My Role & Contribution

In the original team project (5 members), I was responsible for:

- Exploratory Data Analysis (EDA)
- Data quality assessment and preprocessing
- Statistical analysis (trend analysis, stationarity testing)
- Time-series validation using ADF, ACF, and PACF
- ARIMA-based forecasting and model evaluation
- Interpreting results into actionable insights

This repository focuses on **EDA, statistical analysis, and forecasting**
as my core contributions.

---

## 🧠 Methodology

### 1. Exploratory Data Analysis & Statistical Analysis
- Data structure and quality assessment
- Handling missing values using median imputation
- Outlier detection using IQR and capping strategy
- Descriptive statistics and trend exploration
- Stationarity testing with Augmented Dickey-Fuller (ADF)
- Differencing to satisfy ARIMA assumptions
- Autocorrelation analysis (ACF & PACF)

📓 Notebook:
- `notebooks/eda_statistical_analysis.ipynb`

---

### 2. Forecasting
- Country-level time-series forecasting (ASEAN)
- ARIMA model selection per country
- Model evaluation using MAE and RMSE
- 10-year emission forecasts (2021–2030)
- Exportable outputs for reporting and dashboards

📓 Notebook:
- `notebooks/forecasting_arima.ipynb`

---

## 📊 Results

All forecasting outputs are stored in the `results/` folder

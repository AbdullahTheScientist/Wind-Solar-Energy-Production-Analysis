# France Wind & Solar Energy Analysis (2020-2025)

**Author:** Muhammad Abdullah  
**Date:** January 2026  

---

## 📖 Project Overview
This project performs **Exploratory Data Analysis (EDA)** and **Time Series Analysis** on France's renewable energy production data spanning **January 2020 to November 2025**. The focus is on **Solar, Wind, and Mixed energy sources**, analyzing trends, production patterns, and variability over time.

The analysis helps uncover insights into:
- Average and total production by energy source
- Hourly, daily, seasonal trends
- Variability and consistency of different energy sources
- Preparing data for forecasting and machine learning applications

---

## 📊 Dataset
The **Wind & Solar Energy Production Dataset** contains **hourly records from France** covering almost 6 years.

| Property | Value |
|----------|-------|
| Time Period | Jan 1, 2020 – Nov 30, 2025 |
| Total Duration | 5 years, 11 months (2,161 days) |
| Granularity | Hourly measurements |
| Total Records | 51,864 samples |
| Total Features | 9 engineered features |
| Data Quality | 100% complete (0 missing values) |
| Language | English |
| Format | CSV (UTF-8 encoding) |
| File Size | ~2.57 MB |

**Columns include:**  
`Date, Start_Hour, End_Hour, Source, Day_of_Year, Day_Name, Month, Season, Production`

**Energy Sources:** Solar, Wind, Mixed  

---

## ⚡ Key Statistics
- **Total Production:**  
  - Solar: 54,334,685 kWh  
  - Wind: 268,000,228 kWh  
  - Mixed: 3,474 kWh  
  - **Overall Total:** 322,338,387 kWh
- **Average Production per Hour:**  
  - Solar: 5,794 kWh  
  - Wind: 6,308 kWh  
  - Mixed: 1,737 kWh
- **Production Variability (Std Dev):**  
  - Wind: 4,241 kWh  
  - Solar: 2,413 kWh  
  - Mixed: 1,418 kWh  

---

## 🔍 Analysis Highlights
- **Wind energy** dominates total production but shows higher variability.  
- **Solar energy** is more stable and predictable.  
- Seasonal and hourly trends reveal peak production times for each source.  
- The dataset is ideal for **forecasting, regression, classification, clustering, and anomaly detection**.

---

## 📈 Visualizations
The project includes:
- Bar plots comparing total production by source  
- Box plots showing variability  
- Time series line plots for trends from 2020–2025  
- Subplots for diurnal, seasonal, and monthly production patterns  

---

## 🛠️ Tools & Libraries
- **Python** (3.10+)  
- **Pandas & NumPy** – Data manipulation  
- **Matplotlib & Seaborn** – Visualization  
- **Statsmodels ** – Time series analysis

---

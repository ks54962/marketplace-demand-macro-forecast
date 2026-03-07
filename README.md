# Demand Forecasting Under Macroeconomic Uncertainty

This project analyzes whether macroeconomic indicators meaningfully improve short-term demand forecasts beyond historical demand patterns.

Using **NYC taxi trip data**, I built a forecasting pipeline that compares traditional time-series regression models with a machine learning approach (XGBoost) to evaluate how different signals—historical demand vs macroeconomic conditions—affect predictive accuracy.

---

## Key Results

- Processed and aggregated **100M+ NYC taxi trip records** using DuckDB SQL
- Built demand forecasting models using **lag-based time series features**
- Integrated macroeconomic indicators from the **FRED API** (inflation, unemployment, fuel prices)
- Compared **historical regression, macro regression, and XGBoost models**
- Machine learning improved forecasting accuracy from **7.87% → 6.72% MAPE (~15% error reduction)**

---

## Dataset

**NYC Taxi & Limousine Commission (TLC)** trip records were used to construct the demand dataset.

Data processing steps included:

- aggregating taxi trips into **monthly demand totals**
- filtering invalid timestamps
- engineering lag-based time-series features

Macroeconomic indicators were retrieved from the **FRED API**, including:

- CPI (inflation)
- unemployment rate
- U.S. gasoline prices

These variables were aligned to the same monthly frequency as the demand data.

---

## Modeling Approach

Three forecasting approaches were evaluated:

**1. Historical Regression**

Baseline model using only historical demand signals.

Features:
- `lag_1` (previous month demand)
- `lag_12` (same month last year)

---

**2. Macro Regression**

Adds macroeconomic indicators to the historical demand model.

Features:
- lagged demand
- inflation (CPI YoY)
- unemployment
- gas prices

---

**3. Machine Learning Model (XGBoost)**

A nonlinear gradient boosting model used to capture complex relationships between demand history and macroeconomic conditions.

---

## Results

| Model | RMSE | MAPE |
|------|------|------|
| Historical Regression | 347,291 | 7.87% |
| Macro Regression | 317,305 | 7.71% |
| XGBoost | **290,010** | **6.72%** |

### Key Insight

Historical demand patterns already contain strong predictive signal, but the **XGBoost model captured nonlinear interactions between demand history and macroeconomic variables**, producing the most accurate forecasts.

---

## Business Implications

Short-term demand forecasting systems may rely heavily on **observed demand behavior**, since historical patterns already embed much of the macroeconomic signal affecting consumer activity.

However, **machine learning models can improve forecasting accuracy by capturing nonlinear interactions between demand history and economic conditions**, which linear regression models may miss.

This mirrors real-world forecasting environments such as:

- transportation and ride-sharing platforms
- marketplace demand prediction
- supply chain demand planning

---

## Technology Stack

- Python
- Pandas
- DuckDB
- Scikit-learn
- XGBoost
- Matplotlib
- FRED API

---

## Author

Karthik Srinivasan  
M.S. Applied Data Science — University of Southern California
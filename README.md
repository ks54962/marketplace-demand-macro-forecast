# Forecasting NYC Taxi Demand with Macroeconomic Signals

## Overview
This project evaluates whether macroeconomic indicators add incremental predictive value to short-term NYC taxi demand forecasting beyond historical demand patterns alone.

Using over 475 million NYC Taxi & Limousine Commission (TLC) trip records, I construct a monthly demand dataset and integrate external macroeconomic data (e.g., CPI, unemployment, gas prices) from FRED.

The goal is to compare baseline time-series models with macro-enhanced models and assess whether external signals meaningfully improve forecasting performance.



## Data

### Taxi Demand Data
- Source: NYC TLC Trip Record Data  
- Scale: 100M+ trip records  
- Processed using DuckDB for efficient aggregation  
- Aggregated to monthly demand (total trips)

### Macroeconomic Data
- Source: FRED (Federal Reserve Economic Data)  
- Features include:
  - Consumer Price Index (CPI)
  - Unemployment Rate
  - Gas Prices



## Methodology

### 1. Data Processing
- Ingest raw TLC trip data (~100M+ rows)
- Aggregate trips into monthly demand using DuckDB
- Merge with macroeconomic indicators on time index

### 2. Feature Engineering
- Historical demand features:
  - `lag_1`: previous month demand  
  - `lag_12`: same month previous year  
- Macroeconomic features aligned to monthly frequency

### 3. Models
Three models were evaluated:

1. **Historical Baseline (Linear Regression)**
   - Uses only lagged demand features  

2. **Macro-Enhanced Regression**
   - Adds macroeconomic variables  

3. **XGBoost (Nonlinear Model)**
   - Captures interactions between demand and macro signals  



## Results

| Model                     | MAPE  |
|--------------------------|-------|
| Historical Baseline      | 7.87% |
| Macro-Enhanced Regression | 7.71% |
| XGBoost                  | 6.72% |

### Forecast Comparison Across Models
![Model Comparison](figures/model_comparison.png)

### Key Findings
- Historical demand alone provides strong predictive power  
- Macroeconomic variables offer only modest improvements in linear models  
- Nonlinear models (XGBoost) extract additional signal from macro features  



## Conclusion

This project evaluated whether macroeconomic indicators add incremental predictive value to short-term taxi demand forecasting beyond historical demand patterns alone.

Across all models, lagged demand features (e.g., prior month and prior year demand) consistently explained the majority of variation in future demand, highlighting the strength of historical patterns in stable, high-frequency systems.

Incorporating macroeconomic variables into a linear regression framework produced only modest improvements in accuracy, suggesting that their relationship with demand is not fully captured through simple linear effects.

However, when using a nonlinear model (XGBoost), forecast accuracy improved more meaningfully, indicating that macroeconomic conditions may contribute signal through more complex, interaction-driven relationships.

Overall, these results suggest that while historical demand remains the dominant predictor, external macroeconomic factors can provide incremental value when modeled appropriately.



## Repository Structure

    .
    ├── data/                       # (Not included) Raw parquet files
    ├── figures/
    │   └── early_intervention.png  # Visualization used in README
    ├── notebook/
    │   └── analysis.ipynb          # Full analysis and modeling workflow
    ├── README.md
    └── requirements.txt



## Tools & Technologies
- Python (Pandas, NumPy, scikit-learn, XGBoost)
- DuckDB (large-scale aggregation)
- FRED API (macroeconomic data)



## Notes
- Raw TLC data is not included due to size constraints  
- All results are reproducible from publicly available data sources  
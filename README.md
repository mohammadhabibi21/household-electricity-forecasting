# Household Electricity Consumption Forecasting

Time-series analysis and forecasting of more than **2 million minute-level household electricity observations** using Python, seasonal decomposition, Prophet, and walk-forward validation.

## Project Overview

This project analyzes household electricity consumption data to identify temporal patterns, evaluate annual seasonality, compare forecasting approaches, and generate a 24-month scenario forecast.

The workflow emphasizes not only forecasting accuracy, but also:

- data quality and temporal coverage
- appropriate time-series aggregation
- seasonal decomposition
- residual diagnostics
- chronological validation
- comparison with a simple seasonal baseline
- leakage-free model evaluation
- cautious interpretation of long-term forecasts

## Visual Highlights

### Monthly Consumption & Data Coverage

Monthly electricity consumption with periods below 95% data coverage highlighted.

![Monthly electricity consumption and data coverage](assets/monthly-data-coverage.png)

### Seasonal Decomposition

Additive decomposition of the monthly series into observed, trend, seasonal, and residual components.

![Additive seasonal decomposition](assets/seasonal-decomposition.png)

### Walk-Forward Forecast Evaluation

Comparison of actual consumption, Prophet forecasts, and the seasonal-naive benchmark across 22 sequential forecast months.

![Walk-forward forecast comparison](assets/walk-forward-comparison.png)

### 24-Month Scenario Forecast

Prophet scenario forecast from November 2010 through October 2012, including model-based prediction intervals.

![24-month electricity consumption forecast](assets/24-month-forecast.png)

## Dataset

The project uses the **Individual Household Electric Power Consumption** dataset from the UCI Machine Learning Repository.

The raw dataset contains:

- **2,075,259** recorded observations
- minute-level electricity measurements
- data from December 2006 to November 2010
- approximately **1.25% missing measurement values**

The raw dataset is not stored in this repository because of its size.

Official dataset source:

https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption

### Data Setup

The raw dataset is not included in this repository due to its size.

To run the notebook:

1. Download the dataset from the official UCI source above.
2. Extract `household_power_consumption.txt`.
3. Place the file in the working directory used to run the notebook.

The analysis reads the original semicolon-separated file directly:

`household_power_consumption.txt`

## Target Variable

`Global_active_power`

Household global minute-averaged active power, measured in kilowatts.

## Data Quality & Modeling Period

Calendar coverage analysis showed that the first and last months of the dataset are structurally incomplete:

- December 2006
- November 2010

These boundary months were excluded from the main modeling series.

The final analytical dataset contains:

- **46 complete calendar months**
- **January 2007 – October 2010**

Several complete months still contain missing measurements, so monthly coverage was explicitly tracked and used in a sensitivity analysis.

## Analysis Workflow

### 1. Data Preparation

- Parsed date and time fields into a unified datetime variable
- Converted measurement columns to numeric values
- Sorted observations chronologically
- Checked duplicate records and missing values

### 2. Temporal Aggregation

The original minute-level target series was examined at:

- minute
- daily
- weekly
- monthly

Monthly aggregation was selected for the main forecasting analysis because it provides a clearer view of long-term trend and recurring seasonal behavior.

### 3. Trend & Seasonality

The analysis includes:

- 6-month moving average
- 12-month moving average
- additive seasonal decomposition
- comparison of 12-month and incorrectly specified 6-month seasonal periods

The series shows a strong recurring annual pattern and a relatively stable long-term consumption level.

### 4. Residual Diagnostics

Residual diagnostics show that the additive decomposition captures substantial temporal structure but does not fully remove annual dependence.

The Ljung–Box test produced:

- Lag 6: `p ≈ 0.292`
- Lag 12: `p ≈ 0.00034`

The significant annual lag indicates that some recurring temporal structure remains unexplained after decomposition.

## Forecasting

Prophet was evaluated using a chronological train/test split.

### Holdout Evaluation

The final 12 months were held out as unseen test data.

| Model | MAE (kW) | RMSE (kW) |
|---|---:|---:|
| Prophet | **0.0737** | **0.0827** |
| Seasonal Naive | 0.0831 | 0.0915 |

Prophet performed better than the seasonal-naive benchmark on both metrics during the holdout period.

## Data-Coverage Sensitivity

The comparison was repeated using only holdout months with at least 95% valid-data coverage.

| Model | MAE (kW) | RMSE (kW) |
|---|---:|---:|
| Prophet | **0.0884** | **0.0938** |
| Seasonal Naive | 0.0970 | 0.1020 |

Prophet remained stronger on this higher-coverage subset.

## Walk-Forward Validation

To avoid relying on a single holdout period, an expanding-window walk-forward evaluation was performed across **22 sequential forecast months**.

| Model | MAE (kW) | RMSE (kW) |
|---|---:|---:|
| Seasonal Naive | **0.0861** | 0.1194 |
| Prophet | 0.0869 | **0.1113** |

The result is more nuanced than the single holdout evaluation:

- Seasonal Naive achieved a marginally lower MAE.
- Prophet achieved a lower RMSE.
- Prophet therefore does not show a uniform advantage across every evaluation criterion.

This highlights the importance of comparing forecasting models against simple baselines across multiple forecast origins.

## Importance of Yearly Seasonality

Prophet was also evaluated with yearly seasonality disabled.

| Prophet Configuration | MAE (kW) | RMSE (kW) |
|---|---:|---:|
| Yearly seasonality enabled | **0.0737** | **0.0827** |
| Yearly seasonality disabled | 0.2298 | 0.2711 |

Removing annual seasonality caused a substantial deterioration in forecast accuracy, confirming that yearly seasonal structure contains important predictive information.

## 24-Month Scenario Forecast

After model evaluation, Prophet was refitted using the complete monthly modeling series and used to generate a forecast from:

**November 2010 to October 2012**

The forecast preserves the historical annual consumption pattern.

However, it should be interpreted as a **historical-pattern scenario forecast**, not as a definitive long-term electricity-demand prediction.

The model does not include important external drivers such as:

- temperature
- weather extremes
- household occupancy
- electricity prices
- tariff changes
- economic conditions
- structural changes in consumption behavior

## Key Takeaways

- Data-quality checks can materially affect time-series interpretation.
- Annual seasonality is a major source of predictive information in this dataset.
- Prophet outperformed Seasonal Naive in the final holdout period.
- Walk-forward validation produced mixed results, showing that simple seasonal baselines remain highly competitive.
- Forecasting models should be evaluated using chronological validation rather than random train/test splits.
- Long-term forecasts based only on historical consumption should be interpreted cautiously.

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Prophet
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
household-electricity-forecasting/
├── notebook/
│   └── household-electricity-forecasting.ipynb
├── README.md
└── .gitignore
```

## Notebook

The complete analysis, visualizations, diagnostics, forecasting workflow, and interpretation are available in:

`notebook/household-electricity-forecasting.ipynb`

## Author

**Mohammad Hossein Habibi**

Data Analyst | Python | SQL | Power BI | Time Series
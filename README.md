# Sweet Lift Taxi — Hourly Demand Forecasting

**Time-series forecasting · Python · scikit-learn · Random Forest**

This academic project from the TripleTen Data Science program forecasts **the number of taxi orders in the next hour** using historical demand. The business motivation is to help an airport taxi service anticipate periods of high demand and plan driver availability.

> **Status:** Completed and approved academic project (2026). Results shown below are from the original notebook execution, not from a deployed production system.

## At a glance

| Item | Result |
| --- | ---: |
| Original 10-minute observations | 26,496 |
| Hourly observations after aggregation | 4,416 |
| Period analyzed | March–August 2018 |
| Selected model | Random Forest Regressor (140 trees, max depth 18) |
| **Test RMSE (selected model)** | **41.952 orders/hour** |
| Test RMSE (naive lag-1 baseline) | 58.856 orders/hour |
| Improvement in RMSE vs. baseline | **28.7% lower** |
| Project RMSE threshold | 48 orders/hour |

RMSE measures the typical size of prediction errors, with larger errors receiving more weight. Lower is better. The selected model met the project threshold and outperformed the simple baseline on the held-out test period.

## Approach

1. **Preparation:** Parsed timestamps, sorted chronologically, checked missing entries and duplicates, and summed the 10-minute records into hourly order counts.
2. **Exploratory analysis:** Examined trend, average demand by hour/day of week, and daily seasonality.
3. **Feature engineering:** Added hour, weekday, day, month, 1–24-hour lag features, a 168-hour lag and a 24-hour rolling mean shifted by one hour to avoid using the current target.
4. **Validation:** Split data chronologically (`shuffle=False`), kept the last 10% for testing, and compared Linear Regression with two Random Forest configurations on a separate validation set.
5. **Final evaluation:** Refit the selected Random Forest on the development sample and evaluated it once on the test sample; compared with the naive prediction using the previous hour's observed demand.

### Model comparison on validation data

| Model | Validation RMSE |
| --- | ---: |
| Random Forest (max depth 18, leaf size 1) | **29.866** |
| Random Forest (max depth 12, leaf size 2) | 30.236 |
| Linear Regression | 30.317 |
| Naive previous-hour baseline | 47.214 |

## Visual evidence

**Hourly and daily demand with a 24-hour moving average**

![Demand overview](assets/01_demand_overview.png)

**Hourly and weekday demand patterns**

![Time patterns](assets/02_hourly_weekday_patterns.png)

**Actual vs. predicted demand during the first test week**

![Actual versus predicted](assets/04_actual_vs_predicted.png)

Images are exported from the original executed notebook. Plot titles are in Spanish because the course submission was written in Spanish.

## Key findings and limitations

- Taxi demand grew across the observed period and displayed repeated hour-of-day and day-of-week patterns.
- The model tracked many typical variations but **underestimated some abrupt peaks**, which matter most when allocating drivers.
- This is a **one-step-ahead evaluation using previously observed demand** to build lag features, not evidence of an autonomous multi-hour production forecasting pipeline.
- Performance was evaluated on a historical holdout. No deployment, live validation, or measured business impact is claimed.

## Repository contents

```text
sweet-lift-taxi-demand-forecasting/
├── README.md
├── README_ES.md
├── requirements.txt
├── .gitignore
├── assets/
│   ├── 01_demand_overview.png
│   ├── 02_hourly_weekday_patterns.png
│   ├── 03_daily_seasonality.png
│   └── 04_actual_vs_predicted.png
├── data/
│   └── README.md
└── notebooks/
    └── sweet_lift_taxi_forecasting.ipynb
```

## How to reproduce

The original course dataset (`taxi.csv`) is **not distributed here**. If you have an authorized copy, place it in `data/taxi.csv`.

```bash
python -m pip install -r requirements.txt
cd notebooks
jupyter notebook sweet_lift_taxi_forecasting.ipynb
```

Run cells in order. The data path in the notebook is `../data/taxi.csv`, relative to the `notebooks` directory. If working in another notebook environment, adjust the path to where you placed your own authorized copy of the dataset. Training the forest can take a little time on a CPU.

**Academic context:** This project was completed as part of TripleTen's Data Science bootcamp. The notebook contains the student's original analysis and code. The public edition removes the private reviewer notes, omits raw data files and changes the input path for local reproduction. Original reported metrics are retained and have **not** been independently rerun in this packaging step.

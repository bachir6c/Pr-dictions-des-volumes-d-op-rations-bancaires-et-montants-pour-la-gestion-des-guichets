# Cash Flow Forecasting — Banque de l'Habitat du Sénégal

Cash flow forecasting system (transaction amounts and transaction volumes) developed during a Data Scientist internship at Banque de l'Habitat du Sénégal (Sep. 2025 to Janv. 2026).

---

## Context

BHS operates a network of **26 branches** across Senegal. Management teams faced liquidity shortages that were difficult to anticipate due to the high volatility of withdrawal and deposit flows across branches and time periods.

The objective of the project was to **automatically forecast cash flows** — both transaction amounts and number of operations — for each branch over a several-month horizon in order to improve the strategic management of the branch network.

---

## Project Structure

```text
├── PredictionMontant.ipynb     # Transaction amount forecasting by branch
├── PredictionNombre.ipynb      # Forecasting the number of withdrawals and deposits
└── README.md
```

---

## Approach

### Transaction Volume Forecasting (`PredictionNombre.ipynb`)

Dataset: **1,716 days** of historical data (Jan. 2020 – Nov. 2025), using a strict chronological train/test split.

| Split | Period | Size |
|-------|--------|------|
| Train | Jan. 2020 – Sep. 2024 | 1,372 samples |
| Test | Oct. 2024 – Nov. 2025 | 344 samples |

**Multi-model ensemble approach:**
- Random Forest
- XGBoost
- Prophet (Facebook)
- ARIMA (statsmodels)
- Random Forest classifier for dynamic selection of the best-performing model

**Results on the test set:**

| Metric | Withdrawals | Deposits |
|--------|-------------|----------|
| R² | **0.875** | 0.729 |
| RMSE | 471 operations | 131 operations |
| MAE | 326 operations | 88 operations |
| CI Margin (+/-) | 322 operations | 105 operations |

Future forecasts were generated up to **May 23, 2026**.

---

### Transaction Amount Forecasting (`PredictionMontant.ipynb`)

Complete backtesting pipeline for 2025, with branch-level forecasting.

- Preprocessing: **7,361 rows**, **26 cash desks**
- Features: calendar variables, Senegalese public holidays, lag features and rolling statistics
- Models: Random Forest, Gradient Boosting, Prophet
- Strict backtesting: training data up to 12/31/2024, validation starting from 01/01/2025

**Production deployment:** 2,472 forecast rows inserted through SQL MERGE operations into the bank's database, covering forecasts from **01/06/2025 to 11/16/2026**.

---

## Technical Stack

| Category | Tools |
|----------|-------|
| Language | Python 3 |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn (Random Forest, Gradient Boosting) |
| Boosting | XGBoost |
| Time Series | Prophet (Facebook), statsmodels (ARIMA, seasonal decomposition) |
| Database | SQL Server (pyodbc, SQLAlchemy) — MERGE / UPSERT |
| Visualization | Matplotlib |

---

## Key Highlights

- **Complex time series:** strong weekly and monthly seasonality with highly heterogeneous volatility across branches
- **Hybrid approach:** combination of a classifier for dynamic model selection by period and a regressor for deposit forecasting
- **Production deployment:** forecasts were integrated into the bank's database and used by branch-network management teams
- **Confidence intervals:** adjusted for each flow type to provide operational decision boundaries

---

## Author

**Mouhamed Bachir CISSE**  
Data Science Engineering Student — Polytech Lyon (MAM, Class of 2027)  
[LinkedIn](https://www.linkedin.com/in/mouhamed-bachir-cisse-45b871310) | [GitHub](https://github.com/bachir6c)

> Internship completed at Banque de l'Habitat du Sénégal, Dakar — Sep. 2025 to Dec. 2026.  
> The data used in this project is confidential and is therefore not included in this repository.

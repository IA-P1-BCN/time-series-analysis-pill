# Time Series Analysis — Beginner's Pill

Hands-on material for the *Time Series Analysis* pill at **Factoría F5 · Data & AI Bootcamp** (Barcelona), by Nayeli & Elena.

## What you'll learn

- What a time series is and why **order matters**.
- The four components: **trend, seasonality, cycles and noise**.
- **Decomposition**, **autocorrelation (ACF)** and **stationarity**.
- How to split **train / test** without data leakage.
- How to compare a **baseline** with a model using **MAE** and **MAPE**.
- Two real-world applications: **demand forecasting** and **anomaly detection** (predictive maintenance).

## Contents

| File | Description |
| --- | --- |
| `time_series_analysis.ipynb` | Step-by-step notebook with exercises and solutions |
| `requirements.txt` | Python dependencies |

## Results

| Model | MAE (passengers) | MAPE |
| --- | --- | --- |
| Seasonal naive (baseline) | 71.2 | 15.5 % |
| Holt-Winters | 29.0 | 6.4 % |

Test set: the last 24 months of the `flights` dataset (1959–1960).

## How to run

**Google Colab:** upload the notebook and run all cells. Nothing to install.

**Locally:**

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook time_series_analysis.ipynb
```

The `flights` dataset is downloaded automatically by `seaborn`, so you need an internet connection the first time.

## Further reading

- [MathWorks · Time Series Analysis](https://la.mathworks.com/discovery/time-series-analysis.html)
- [statsmodels · Time series analysis](https://www.statsmodels.org/stable/tsa.html)

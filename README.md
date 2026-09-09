# US Non-Farm Payroll (NFP) Forecasting ML Model

A machine-learning project for forecasting the US Non-Farm Payroll (NFP) monthly employment change using macroeconomic indicators retrieved dynamically from the Federal Reserve Economic Data (FRED) API.

The project is designed as a time-series forecasting / economic ML experiment with an emphasis on realistic out-of-sample validation and avoiding look-ahead bias.

## Project Overview

The model forecasts monthly NFP employment changes by decomposing payroll growth into:
- Private-sector employment
- Government-sector employment

The final NFP point forecast is calculated as:
**Total NFP Forecast = Private Payroll Forecast + Government Payroll Forecast**

The notebook also evaluates uncertainty using empirical residual-based probability intervals.

## Data Sources

The model retrieves data directly from FRED.

### Target series
| FRED Series | Description |
|---|---|
| PAYEMS | Total nonfarm payroll employment |
| USPRIV | Private-sector employment |
| USGOVT | Government employment |

### Macroeconomic features
| FRED Series | Feature |
|---|---|
| ADPMNUSNERSA | ADP employment change |
| ICSA | Initial unemployment claims |
| CCSA | Continuing unemployment claims |
| CES0500000003 | Average hourly earnings |
| T10Y2Y | 10Y–2Y Treasury yield spread |
| VIXCLS | VIX volatility index |
| WEI | Weekly Economic Index |

Additional engineered features include claims momentum and calendar/seasonality variables.

## Methodology

### 1. Data ingestion
The notebook connects to FRED using `fredapi` and retrieves the latest macroeconomic observations.

### 2. Feature engineering
The model creates:
- Employment changes
- Monthly averaged claims
- Wage growth
- Yield-curve spread
- VIX and Weekly Economic Index features
- Claims momentum
- Month sine/cosine seasonality features

### 3. Lagging and leakage prevention
Economic features are shifted by one month so the model does not use information that would not have been available at forecast time.
This is an important part of the project because the goal is to simulate a real pre-release NFP forecast rather than a hindsight prediction.

### 4. Rolling-window training
The latest version uses a rolling training window rather than relying on the entire historical period.
Default configuration:
- Start date: 2010-01-01
- Backtest months: 12
- Rolling training window: 72 months
- Minimum training history: 48 months
- Recent validation window for uncertainty bands: 24 months

### 5. Model
The point forecast uses two HuberRegressor models:
- Private-sector payroll model
- Government payroll model

The two forecasts are summed to produce the total NFP forecast.
Huber regression is used because it is more robust to extreme observations than ordinary least-squares regression and, in this project, avoids the excessive coefficient shrinkage observed with the earlier Lasso approach.

### 6. Walk-forward backtesting
For each historical target month:
- Only information available before the target month is used.
- The model is trained on the rolling historical window.
- The target month is forecast.
- The prediction is compared with the actual NFP release.
- The process moves forward one month.

This provides a more realistic evaluation than random train/test splitting.

### 7. Probability intervals
The project estimates 80% and 95% forecast intervals from the model's recent historical forecast errors.
The latest version uses an empirical residual approach:
- Generate recent historical forecasts.
- Calculate actual minus predicted errors.
- Estimate residual percentiles.
- Add those residual percentiles to the current point forecast.

This makes the uncertainty bands dependent on the model's recent forecasting behavior.

### Latest Backtest Snapshot
The notebook contains a rolling 12-month backtest for the most recently available released months.
The reported v3 results include:
- MAE: approximately 114.6K jobs
- Average bias: approximately +82.2K jobs
- 80% interval capture: approximately 58.3%
- 95% interval capture: approximately 66.7%

These results show that the model is still imperfect and tends to over-forecast in the evaluated period. The confidence intervals also do not yet achieve their nominal coverage targets.
These metrics should therefore be treated as an honest model-development benchmark rather than a claim of production-level forecasting accuracy.

## Project Structure

Recommended GitHub structure:
```
NFP-Forecasting/
│
├── NFP_GitHub.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

The notebook currently contains multiple experimental model versions. For a polished portfolio repository, keep the final version as the main notebook and move older experiments into an optional `experiments/` directory.

## Installation

Create a virtual environment and install the required packages:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:
```powershell
.venv\Scripts\activate
```

Install dependencies:
```bash
pip install pandas numpy scikit-learn fredapi
```
Or:
```bash
pip install -r requirements.txt
```

## FRED API Key

The notebook requires a FRED API key.
Do not hard-code your API key in GitHub.
Set it as an environment variable instead.

macOS / Linux:
```bash
export FRED_API_KEY="YOUR_FRED_API_KEY"
```

Windows PowerShell:
```powershell
$env:FRED_API_KEY="YOUR_FRED_API_KEY"
```

Then run the notebook.

## Running the Project

Launch Jupyter:
```bash
jupyter notebook
```
Open: `NFP_GitHub.ipynb`
Run the cells from top to bottom.
The notebook retrieves current FRED data, performs feature engineering, runs walk-forward validation, and generates the forecast.

## Important Limitations

This is a research / portfolio ML project, not a guaranteed NFP prediction system.
Important limitations include:
- NFP data is frequently revised.
- Initial releases can differ substantially from later revised values.
- Macroeconomic relationships can change between economic regimes.
- A 72-month rolling window can become noisy if the sample is too small.
- Forecast intervals are empirical and are not guaranteed to achieve their nominal coverage.
- The model does not incorporate every variable that can affect payroll releases.
- The project does not model the full BLS release process or benchmark revisions.
- Forecasting economic data is inherently uncertain.

## Why This Project Is Interesting

The main focus is not simply choosing a machine-learning algorithm. The project emphasizes the forecasting process:
- Real-time economic data ingestion
- Feature engineering
- Time-aware validation
- Look-ahead-bias prevention
- Rolling-window modeling
- Robust regression
- Component-based forecasting
- Forecast uncertainty
- Post-release validation

This makes the project a useful demonstration of practical machine-learning techniques applied to macroeconomic forecasting.

## Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- FRED API
- fredapi
- Jupyter Notebook
- Git / GitHub

## Disclaimer
This project is for educational and research purposes only.
It is not financial advice and should not be used as the sole basis for trading or investment decisions.

## Author
**Chaitanya Hanmathgundam**  
AI / ML Engineer | Machine Learning | Generative AI | Data Science

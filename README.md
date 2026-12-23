# Forecasting Brent Crude Returns: a Walk-Forward Study (v1)

> Can lagged market and geopolitical data forecast Brent's next-day return, and what happens when a real shock hits?
> A leakage-aware walk-forward comparison of ARIMAX + ElasticNet, XGBoost, an LSTM and an ensemble, on daily data since 2021.

**Status:** v1 complete (presented December 2026). v2 in progress: Brent-specific variables and a simple-to-complex model ladder (see [Roadmap](#roadmap-v2)).
*Research project. Not investment advice.*

## TL;DR

<!-- Update the bracketed values with your final run before publishing. -->
- **Forecast accuracy:** no model beat the naive benchmark. Out-of-sample R² against the expanding historical mean was negative for all models ([range]); Diebold-Mariano p-values were [range].
- **Trading results were unstable.** The same model's Sharpe ratio ranged from [low] to [high] depending on timing (H), roll-day treatment and data fixes, and the best results came from [N] days after the 28 Feb 2026 shock. I treat them as fragility, not as an edge.
- **Method:** walk-forward evaluation, tuning only inside training windows, delayed inputs, and a look-ahead leak found and fixed (weekly series filled by interpolation).
- **Feedback received:** simpler models and variables closer to Brent. That is the plan for v2.

<img width="678" height="494" alt="image" src="https://github.com/user-attachments/assets/a51c8b24-8b6e-4942-b99a-e138fb190941" />

## Question and scope

Target: Brent's daily return (front-month futures). Sample: daily data from 2021 (after the COVID distortions) to 30 Oct 2026. Evaluation: out-of-sample forecasts from an expanding window, first forecast on 27 Dec 2023.

## Data

| Variable | What it measures | Source | Frequency |
|---|---|---|---|
| Brent (target) | Brent crude oil futures (front month) | Yahoo Finance via `yfinance` (BZ=F) | Daily |
| WTI | West Texas Intermediate futures | Yahoo Finance (CL=F) | Daily |
| DXY | US dollar index | Yahoo Finance (DX-Y.NYB) | Daily |
| OVX | CBOE crude oil implied-volatility index | Yahoo Finance (^OVX) | Daily |
| US10Y | US 10-year Treasury yield | Yahoo Finance (^TNX) | Daily |
| Henry Hub gas | Natural gas futures | Yahoo Finance (NG=F) | Daily |
| GPR | Geopolitical Risk index (Caldara and Iacoviello) | matteoiacoviello.com/gpr_files | Daily |
| RIG | Baker Hughes rig count, North America | rigcount.bakerhughes.com/na-rig-count | Weekly |
| Stock | US weekly crude oil stocks | EIA API v2 (`/v2/petroleum/stoc/wstk/data`) | Weekly |

The raw data is **not** committed (see `data/README.md`). Notebook 01 downloads and merges everything.

### Data decisions that change the results
- **April 2020:** the negative WTI price window is removed.
- **Roll days:** continuous futures contain contract-roll jumps. Excluding every first trading day of the month also removes real moves (for example 2 Mar 2026), so results with and without them can be compared.
- **Weekly series (RIG, Stock):** an early version interpolated them to daily values, which leaks next week's value into this week. They are now aligned to their **publication date** and forward-filled.
- **Close times:** DXY, OVX and the yield close after Brent settles, so a delay setting H is used (below).

## Data transformation and feature engineering

Price and index levels are non-stationary, so every series is transformed before modelling.

| Variable | Transformation | Reason |
|---|---|---|
| Brent (target), WTI, Henry Hub gas | Daily log return, ln(P_t / P_t-1) | Removes the trend; comparable scale across prices |
| DXY, OVX, US10Y, Brent-WTI spread, rig count, crude stocks | First difference, X_t - X_t-1 | Indices, yields in percentage points, or series that can be near zero or negative, where changes are more natural than percentage returns |
| GPR | Used in levels | Treated as stationary ([ADF and KPSS results in results/tables/stationarity.csv]) |

- **Spread:** defined as [Brent minus WTI, in USD per barrel], using the daily change.
- **Weekly series (RIG, Stock):** aligned to their publication date and forward-filled first, then differenced, so a change appears only on the day the new figure becomes public.
- **Lagged inputs:** each variable enters with lags H to H+[4] (tabular models) or as a sliding window of [10] days (LSTM), so every input is known before the forecast.
- **Engineered features (final models):** rolling means of Brent's daily return over [5 and 20] days and an exponentially weighted average with span [10]. They are computed on past data only, with the window ending H days before the target.
- **Scaling:** inputs are standardised using the training-window mean and standard deviation only, then applied to the test block.

## Method

- **Walk-forward, expanding window.** First training window of 700 trading days, refit every 40 days, forecast the next 40 days.
- **Tuning only inside the training window:** ElasticNet with time-series cross-validation; XGBoost with a time-ordered grid search; LSTM with a small grid, a time-ordered validation slice and early stopping, averaged over several seeds.
- **Models:** ARIMAX + ElasticNet (ARIMA order chosen by AIC among three small candidates), XGBoost, LSTM, and an equal-weight ensemble.
- **Timing H:** H = 2 means inputs end two days before the return being predicted, so they are known before entry. H = 1 is reported as an optimistic sensitivity.
- **Benchmarks:** expanding historical mean and zero forecast.
- **Trading rule:** long if the forecast is positive, short if negative; 5 bps cost per unit of turnover; also a volatility-scaled version.

## Metrics

Out-of-sample R² versus the historical mean, relative RMSE, direction accuracy versus the best constant guess, Diebold-Mariano test, annual return and volatility, Sharpe ratio, maximum drawdown, turnover and net equity curves. Definitions are in the presentation (`docs/`).

## Results

**For H=2**

![alt text](image-1.png)

![alt text](image-2.png)

-  No model beat a naive benchmark on forecast accuracy (out-of-sample R² was negative for all).
- Trading results looked impressive in some runs and negative in others. The same model's Sharpe ratio moved from below zero to above 1 depending on settings and on a handful of days around the 28 Feb 2026 shock. That is a warning about backtest fragility, not an edge.

 - H = 2: ensemble Sharpe 1.39 and ARIMAX 1.47 vs 0.25 for buy-and-hold

## Limitations

- Sharpe ratios over about 3 years have wide confidence intervals; the post-attack window is only about 150 to 175 trading days.
- Results changed with timing, roll-day treatment and small sample changes: the ranking of models is not stable.
- The LSTM grid was widened after the first results; several variants were tried (multiple testing).
- Continuous futures, a flat 5 bps cost, no financing or liquidity constraints.
- Yahoo Finance data is unofficial and can change between downloads.

## Reproducing

```bash
git clone <this repo> && cd brent-forecasting
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                   # add your EIA API key
```

Run the notebooks in order: `01_data_extraction` → `02_exploration` → `03_models_walk_forward`.
Settings used for each run are saved in `results/run_settings.json`. The LSTM is not bit-for-bit reproducible on GPU; results vary slightly with seeds.

## Repository structure

```
brent-forecasting/
├── README.md
├── LICENSE
├── requirements.txt
├── .env.example            # EIA_API_KEY placeholder
├── notebooks/
│   ├── 01_data_extraction.ipynb
│   ├── 02_exploration.ipynb
│   └── 03_models_walk_forward.ipynb
├── data/                   # raw data not committed; see data/README.md
├── results/
│   ├── tables/             # metric tables (CSV)
│   ├── figures/            # equity curves, diagrams
│   ├── forecasts/          # saved forecasts per run (optional)
│   └── run_settings.json   # settings fingerprint of the headline run
└── docs/
    └── presentation.pdf
```

## Roadmap (v2)

- Variables closer to Brent: Brent-WTI spread, Brent spot basis, European gas (TTF), EUR/USD, USD/NOK, European energy shares.
- A complexity ladder: benchmarks, AR, OLS/ridge on a few variables, ElasticNet, shallow boosting; keep complexity only if it pays out of sample.
- A volatility-forecasting track (GARCH / HAR) and extra metrics (MAE, rank IC, Clark-West test).
- A pre-declared hold-out period.

## References

- Caldara, D. and Iacoviello, M. (2022). Measuring Geopolitical Risk. *American Economic Review*, 112(4).
- Campbell, J. and Thompson, S. (2008). Predicting excess stock returns out of sample. *Review of Financial Studies*.
- Diebold, F. and Mariano, R. (1995). Comparing predictive accuracy. *Journal of Business and Economic Statistics*.

## Disclaimer, license and contact

For research and education only; not investment advice. Code under the MIT License. Data belongs to its providers; check their terms before reuse.

Author: **Raúl Valerio**  ·  [linkedin.com/raulvalerio](https://www.linkedin.com/in/raul-valerio/)

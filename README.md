# Systematic Commodity Trading Research

Research portfolio exploring momentum, mean reversion, and machine-learning trade filters across 12 commodity futures proxies.

## Research question
Can machine-learning filters improve long-only commodity momentum performance after trading costs?

## Preliminary findings (historical exploratory evaluation)

| Strategy | Net CAGR | Sharpe | Max drawdown |
|---|---:|---:|---:|
| Long-only momentum | 2.85% | 0.2551 | -35.76% |
| Logistic Regression filter | -2.59% | -0.0959 | -43.33% |
| Random Forest filter | 0.11% | 0.0880 | -38.11% |
| Gradient Boosting filter | -1.77% | -0.0113 | -53.65% |

Results are user-reported from 2,016 historical evaluation dates (2018-07-10 to 2026-07-27), with 16 sequential test windows, 756 training days, 126 testing days and 5-day label purge. They are **provisional**, not independently audited or live returns. The evaluation period has been used during research development, and the execution/prediction boundary audit remains incomplete.

## Methods
- Universe: WTI Oil, Brent Oil, Natural Gas, Gold, Silver, Copper, Corn, Wheat, Soybeans, Coffee, Sugar, Live Cattle.
- Weekly rebalancing; one-observation signal lag; 10 bps per unit of turnover assumed.
- Logistic Regression, Random Forest, and Histogram Gradient Boosting compared with unfiltered long-only momentum.
- Classification target: positive compounded return over the following five trading observations.

## Repository layout
- `notebooks/`: cleaned, reproducible research notebooks (to be added after audit).
- `src/`: reusable signal, execution, risk and ML modules (to be added).
- `tests/`: execution timing, missing-data and accounting tests (to be added).
- `results/`: reviewed summary tables, excluding raw proprietary data.
- `data/`: instructions only; raw downloaded data not committed.

## Reproducing the work
1. Create a Python 3.12 virtual environment.
2. Install dependencies: `pip install -r requirements.txt`.
3. Obtain and verify appropriately licensed commodity futures data. The development notebook used Yahoo Finance continuous futures tickers via `yfinance`; historical data can change.
4. Add cleaned notebooks and run from a fresh kernel in sequence. **The repository is currently a publication scaffold, not a complete reproducible backtest.**

## Limitations
- Continuous futures proxies may not represent investable rolled futures returns; roll yield, contract specifications, margin/collateral and execution slippage require explicit treatment.
- The historical data and model-selection process have been repeatedly inspected; reported walk-forward performance is exploratory.
- Simplified cost and portfolio drift assumptions; final timing and boundary audits are outstanding.
- No investment advice or claim of deployable profitability.

## Next work
1. Audit signal availability, weekly rebalance timestamps, and positions at test-window boundaries.
2. Verify futures return construction and data provenance.
3. Add reproducible modules, automated tests and final audited tables.
4. Reserve a genuinely untouched future period for confirmation.

## License
MIT License for original code and documentation; third-party data remain subject to their providers' terms.

# Artem Verpakhovskii

Data scientist. Risk modeling, forecasting, econometrics, ML services.

## Projects

**[cbr-mortgage-parser](https://github.com/verp19/cbr-mortgage-parser)** (September-December 2026) -
mortgage lending in 82 Russian regions: a parser of Bank of Russia open data and a one-month-ahead forecast.
Six models compared in a walk-forward backtest, and the simplest one won. MLflow, GitHub Actions,
monitoring.

**[price-elasticity](https://github.com/verp19/price-elasticity)** (April 2026) - how demand reacts to price
when prices are not random: OLS, fixed effects and instrumental variables on a simulated market with a known
answer and on open US data. Part of a larger project on demand forecasting and dynamic pricing: this is the
piece that can be shown on open data. Useful wherever prices are set by people who watch demand: tickets,
retail, subscriptions.

**[registry-matching](https://github.com/verp19/registry-matching)** (July-December 2026) - linking two
versions of a public register that has no stable IDs: address parsing, matching by levels and two
independent checks of the links.

**[space-progression-index](https://github.com/verp19/space-progression-index)** (July 2026) - a passing
metric of my own on StatsBomb 360 data: how much space a pass gains. It describes single passes and team
patterns, and its reliability tests show how much data a player ranking needs: about 100 passes under
pressure, while a World Cup gives 17. The same tests can check any new player metric before it is used for
scouting.

## Stochastic processes

Three study projects for a course on stochastic processes that ran in September-December 2026: the models
are from the textbook, the data and the checks are my own.

**[short-rate](https://github.com/verp19/short-rate)** - the Russian overnight rate as the key rate plus a
spread: a Markov chain of the board's decisions, Poisson shocks and an Ornstein-Uhlenbeck process. From a
week to a quarter ahead it forecasts better than Vasicek, CIR and a random walk.

**[business-time](https://github.com/verp19/business-time)** - are share returns normal on the market's own
clock? The number of trades as a time change, variance gamma and NIG models, and a backtest of loss
forecasts on 24 shares of Moscow Exchange.

**[event-clustering](https://github.com/verp19/event-clustering)** - from a Poisson process to a Hawkes
process on an earthquake catalogue: four models of event times, scored on 12 years they have not seen. The
same model describes orders, defaults and insurance claims.

## Skills

- **Languages** - Python, SQL, some JavaScript for dashboards
- **Data** - cleaning and joining survey and registry data, ETL into Parquet and SQLite
- **Modeling** - pandas, scikit-learn, statsmodels, gradient boosting (LightGBM, CatBoost, XGBoost), PyTorch,
  time series from ARIMA to boosting on lags
- **Validation** - cross-validation, bootstrap, out-of-time and external test sets, calibration, SHAP
- **Services** - FastAPI, Docker, Streamlit, MLflow, pytest

## Contact

Telegram: [@verp19](https://t.me/verp19)

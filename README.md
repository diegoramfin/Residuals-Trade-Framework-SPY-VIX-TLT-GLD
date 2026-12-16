# Residual Trading Framework: SPY vs VIX, TLT and GLD (ARDL Engine)

An ARDL model explains SPY with volatility, Treasuries and gold; deviations from the fitted value become mean-reversion signals. A random-forest layer and a walk-forward version with a drawdown stop follow. Everything is estimated on 2020–2022 and tested on 2023–2024.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Residuals-Trade-Framework-SPY-VIX-TLT-GLD/blob/main/Residual_Trades_Framework_ARDL_Engine.ipynb)

## Data

Daily adjusted closes from Yahoo Finance, 2020 to 2024: SPY, TLT, ^VIX and GLD. 2020–2022 is the training period and 2023–2024 the test period.

## What is inside

- ARDL lag selection by AIC on the training period, with those coefficients applied unchanged to the test period
- Causal smoothing (7-day EMA) of the residual, a 20-day adaptive z-score, ±1.0 entry and ±0.5 exit, positions held until exit
- Signals formed at the close and traded the next day
- A random-forest direction classifier on residual lags, rolling statistics, TLT returns and the VIX level
- A walk-forward version retrained every 21 days on the previous two years, with a 15% drawdown circuit breaker

## Results from the saved run

All figures are out of sample (2023–2024), before costs. Buy-and-hold SPY returned 57.6% over the same period.

| Strategy | Return | Sharpe | Max drawdown |
| --- | --- | --- | --- |
| Static residual rules | 0.1% | 0.05 | −9.7% |
| Random forest (trained on 2020–2022) | −19.3% | −1.22 | −22.0% |
| Walk-forward random forest | 8.3% | 0.51 | −9.9% |

- AIC selects ARDL(1, 3, 1) on the training data, with VIX the dominant regressor.
- The honest conclusion: once look-ahead is removed, the residual signal does not beat buy-and-hold in a strong bull market.

## Running it

Open the notebook in Colab and run all cells. It needs `yfinance`, `statsmodels`, `scipy` and `scikit-learn`.

## Known limitations

- No transaction costs; thresholds were set by hand.
- The model is in price levels, which are non-stationary; a returns or cointegration (ECM) form would be more robust.

### Fixed in this version

- The Savitzky-Golay filter was centered, so each smoothed value used the next three days. It is replaced by an exponential moving average.
- Signals are now lagged one day, positions persist between the entry and exit bands, and all reported results are out of sample.
- The ML target is the next day's direction (it was labeled next-week), and the walk-forward window is two years of daily data (it was 156 days, labeled three years).
- These fixes remove an earlier +207.6% walk-forward result that came from date misalignment.

## License

MIT

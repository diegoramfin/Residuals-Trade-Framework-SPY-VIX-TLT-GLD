# Residual Trading Framework: SPY vs VIX, TLT and GLD (ARDL Engine)

An ARDL model explains SPY with volatility, Treasuries and gold; deviations from the fitted value become mean-reversion signals. A random-forest layer and a walk-forward version with a drawdown stop follow.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Residuals-Trade-Framework-SPY-VIX-TLT-GLD/blob/main/Residual_Trades_Framework_ARDL_Engine.ipynb)

## Data

Daily adjusted closes from Yahoo Finance, 2020 to 2024: SPY, TLT, ^VIX and GLD.

## What is inside

- ARDL lag selection by AIC on price levels
- Savitzky-Golay smoothed residuals, an adaptive 7-day z-score, ±1.0 entry and ±0.5 exit
- A static backtest against buy-and-hold SPY
- A random-forest direction classifier on residual lags, rolling statistics, TLT and VIX
- Walk-forward retraining with probability thresholds and a 15% drawdown circuit breaker

## Results from the saved run

- AIC selects ARDL(1, 3, 1); SPY's own lag has a coefficient of 0.99.
- Static rules: −92.2% cumulative return against +94.6% for buy-and-hold SPY.
- Random-forest layer: −57.1%.
- Walk-forward version: +207.6% with a Sharpe of 2.39, which the notebook itself flags as likely caused by date misalignment.

## Running it

Open the notebook in Colab and run all cells. It needs `yfinance`, `statsmodels`, `scipy` and `scikit-learn`.

## Known limitations

- The Savitzky-Golay filter is centered, so each smoothed residual uses the next three days of data.
- Signals are not lagged before they are applied to returns.
- The ARDL model is fit once on the full sample, so residuals are in-sample.
- Positions do not persist between the entry and exit bands; days in between are flat.
- The ML target is called "next-week" but is the next day's return on daily data, and a 156-row training window is about seven months, not three years.
- The walk-forward result is not reliable for the reasons above.

## License

MIT

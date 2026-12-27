# Bitcoin Price Direction Analysis

This project explores whether technical indicators and market sentiment can help predict Bitcoin's price direction over the next three days. It also tests how trend and confidence filters change a simple trading strategy.

> **Known issue:** the strategy backtest has look-ahead bias. It uses each day's closing data to decide a trade, then counts that same day's return, which isn't possible in real trading. I've removed the strategy returns published earlier until the backtest is corrected and rerun. This project is for learning and is not financial advice.

## Approach

1. **Baseline model:** a Random Forest classifier using daily returns, RSI and volatility.
2. **Sentiment:** adds the Crypto Fear & Greed Index.
3. **Confidence filter:** acts only when the model is more than 60% confident.
4. **Trend filter:** acts only when the signal agrees with the 200-day moving average (EMA).

The later models use a time-based split, training on the first 70% of the data and testing on the most recent 30%.

## Results so far

In an earlier run, accuracy was 49.5% for the baseline and 53.7% with sentiment added. That is only slightly better than a coin flip. The notebook downloads the latest two years of prices each time, so results will change between runs.

SHAP is used to show which features influence the model's predictions most.

## Tools

- **Data:** `yfinance` for prices, Alternative.me API for sentiment
- **Modeling:** Scikit-learn (Random Forest)
- **Analysis:** SHAP, Plotly, Seaborn, `ta`

## Next steps

- Shift the signals by one day so each trade uses only earlier data
- Rerun the backtest with trading fees and save the results in the notebook
- Test across several time periods instead of one split

## How to run it

Open `Crypto_Analysis.ipynb` in Jupyter or Google Colab and run the cells in order. The first cell installs most of the packages. If they are missing, also install `scikit-learn` and `shap`.

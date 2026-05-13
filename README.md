
#  AI-Driven Crypto Intelligence & Regime Filtering

This project implements a sophisticated Machine Learning pipeline designed to predict Bitcoin price direction while actively managing risk through institutional trend-filtering. It moves beyond simple technical analysis by integrating **market sentiment** and **macro-regime detection**.

##  Key Achievements

* **Sentiment Alpha:** Integrated the Crypto Fear & Greed Index, boosting model accuracy by **~4.2%** (from 49.5% to 53.7%).
* **Risk Mitigation:** Developed a **200-day EMA Regime Filter** that outperformed the market by **17.3%** during the 2026 drawdowns.
* **Explainable AI:** Utilized SHAP (SHapley Additive exPlanations) to prove that Volatility and RSI are the primary drivers of 72-hour price shifts.

---

##  The Technical Stack

* **Data:** `yfinance` (Price/Macro), `Alternative.me API` (Sentiment)
* **Modeling:** `Scikit-Learn` (Random Forest Classifier)
* **Analysis:** `SHAP` (Model Explainability), `Plotly` (Interactive Volatility Mapping)
* **Validation:** Time-Series Cross-Validation (to prevent data leakage)

---

##  Strategy Evolution

The project documents the evolution of a quantitative strategy across four stages:

1. **Baseline ML:** Standard features (RSI, Volatility). *Result: ~50% Accuracy (Coin flip).*
2. **Sentiment Injection:** Adding Fear & Greed scores. *Result: 53.7% Accuracy.*
3. **Confidence Filtering:** Only trading when the model is >60% sure.
4. **Regime Overlay (The "Hail Mary"):** Only trading in alignment with the 200-day EMA. **(This was the winning defensive strategy).**

---

##  Results Summary

| Strategy | Total Return | Comparison vs. BTC |
| --- | --- | --- |
| **Bitcoin Buy & Hold** | -29.69% | Baseline |
| **Standard ML Long/Short** | -37.11% | Underperformed |
| **Trend + ML Strategy (Final)** | **-12.39%** | **Outperformed by +17.3%** |

> **Conclusion:** While the market plummeted, the Trend-Filtered ML model successfully identified "No-Trade Zones," preserving capital by moving to cash during high-risk regimes.

---

### Why this is "Wholesome" for your GitHub:

1. **It shows Honesty:** You aren't claiming you made 1,000,000%. You are showing how you **managed risk**, which is what real pros care about.
2. **It shows Depth:** You used SHAP and Time-Series splits, proving you know the common pitfalls of ML in finance.
3. **Visuals:** Once you upload this, you can include the **Magenta Line vs. Gray Line** plot to immediately catch a viewer's eye.


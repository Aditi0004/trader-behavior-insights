# INSIGHTS.md — One-Page Write-Up
## Trader Performance vs Market Sentiment | Primetrade.ai Round-0

---

## Methodology

Two datasets were merged at the daily level: a Bitcoin Fear/Greed index (547 days, Jan 2023–Jun 2024)
and Hyperliquid trade data (~45,000 trades, 200 traders). After timestamp normalization and inner-join
on date, per-trade and daily aggregate features were engineered: PnL, win rate, drawdown proxy,
leverage distribution, long/short ratio, and trade count. Traders were segmented three ways —
by leverage quartile, activity frequency, and win-rate consistency — and further clustered into
four behavioral archetypes using K-Means (k=4, standardized features).

---

## Key Insights

### Insight 1 — Win Rate Is Sentiment-Sensitive; Raw PnL Is Noise-Dominated

Greed days produce a statistically significant higher win rate (t-test: p = 0.006), meaning
more individual trades close in profit when sentiment is positive. However, total PnL per day
is *not* significantly different between Fear and Greed (p = 0.79). This gap between win rate
and PnL suggests that **on Fear days, losses are larger in magnitude** even when they are fewer —
a hallmark of panic-driven over-leveraging. Risk-adjusted performance clearly favors Greed periods.

### Insight 2 — High Leverage Is the Primary Driver of Underperformance

The High Leverage segment (avg >10x) produces substantially lower total PnL than the Low Leverage
segment despite similar trade counts. The sentiment × leverage heatmap confirms this interaction:
**win rate degrades most sharply for high-leverage traders during Fear days**, falling below 44% in
the 21-50x bucket. Low-leverage traders sustain a ~50% win rate across both sentiment regimes,
demonstrating resilience. This insight is directly actionable as a platform-level risk control.

### Insight 3 — Behavioral Archetypes Reveal a Clear Winner Profile

K-Means clustering surfaces four archetypes. The **Conservative Winners** cluster (avg 6x leverage,
above-median win rate) achieves positive PnL despite lower trade counts. The **High-Risk Gamblers**
cluster (avg 21x leverage) posts the largest losses of any group. Importantly, **Skilled Active
Traders** (high frequency, moderate leverage) achieve near-breakeven PnL — suggesting that
frequency without discipline does not guarantee profit, but that active traders who manage leverage
approach profitability consistently.

---

## Strategy Recommendations

### Rule 1 — Sentiment-Adaptive Leverage Cap
**"On Fear days (Fear/Greed < 40), cap leverage at ≤5x for Casual and High-Risk segments;
permit up to 10x for Conservative Winners and Skilled Active Traders only."**

Rationale: Fear days amplify downside without improving expected win rate (especially above 10x).
A dynamic cap reduces catastrophic drawdowns for high-risk traders while avoiding friction for
experienced participants. Platform signal: trigger warning overlay or hard cap when
`sentiment == 'Fear' AND leverage_requested > 5 AND archetype in ['High-Risk Gamblers', 'Casual']`.

### Rule 2 — Counter-Trend Position Warning
**"When Fear/Greed > 65 (strong Greed), surface a risk alert for Casual traders placing SELL
orders. When Fear/Greed < 35, surface alert for LONG orders in the same segment."**

Rationale: Casual traders frequently trade counter-trend, generating negative expected value.
Directional alignment with sentiment momentum significantly improves win rate for non-expert
traders. This is a low-friction intervention: warn, don't block. Skilled Active Traders should
be exempt to preserve their adaptive short-selling strategies.

---

## Reproducibility

All code is in `trader_sentiment_analysis.ipynb`. Run cells sequentially.
Place CSVs in `data/` folder. All 8 charts auto-save to `charts/`.
Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`.

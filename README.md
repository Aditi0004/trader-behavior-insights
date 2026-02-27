# Trader Performance vs Market Sentiment — Primetrade.ai Round-0 Assignment

## Overview

This project analyzes how Bitcoin Fear/Greed sentiment correlates with trader behavior and
performance on the Hyperliquid DEX. The analysis covers data preparation, behavioral segmentation,
statistical testing, predictive modeling, and actionable strategy rules.

---

## Repository Structure

```
trader_analysis/
├── trader_sentiment_analysis.ipynb   # Main notebook (all Parts A/B/C + Bonus)
├── analysis.py                       # Standalone Python script (same analysis)
├── README.md                         # This file
├── INSIGHTS.md                       # One-page write-up of findings
├── data/                             # Place your CSV files here
│   ├── fear_greed.csv
│   └── hyperliquid_trades.csv
└── charts/                           # Auto-generated output charts (8 PNGs)
    ├── chart1_performance_by_sentiment.png
    ├── chart2_behavior_by_sentiment.png
    ├── chart3_timeseries.png
    ├── chart4_segments.png
    ├── chart5_heatmap_sentiment_leverage.png
    ├── chart6_pnl_distribution.png
    ├── chart7_archetypes.png
    └── chart8_feature_importance.png
```

---

## Setup & How to Run

### Requirements

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
# Optional for Streamlit dashboard:
pip install streamlit plotly
```

Python 3.9+ recommended.

### Steps

1. **Clone / download** this repository.

2. **Place the datasets** in the `data/` folder:
   - `fear_greed.csv` — columns: `Date`, `Classification`, (optionally `Value`)
   - `hyperliquid_trades.csv` — columns: `account`, `symbol`, `time`, `side`,
     `execution_price`, `size`, `leverage`, `closedPnL`, `start_position`, `event`

3. **Run the notebook:**
   ```bash
   jupyter notebook trader_sentiment_analysis.ipynb
   ```
   The notebook auto-detects whether real CSVs are present.
   If they are missing, it generates synthetic data for demonstration.

4. **Or run the script directly:**
   ```bash
   python analysis.py
   ```
   Charts are saved to `charts/`.

---

## Datasets

| Dataset | Source | Key Columns |
|---------|--------|-------------|
| Fear/Greed Index | Google Drive (provided) | Date, Classification, Value |
| Hyperliquid Trades | Google Drive (provided) | account, closedPnL, leverage, side, time, size |

---

## Methodology Summary

### Part A — Data Preparation
- Loaded both CSVs, documented shape, missing values, duplicates
- Converted `time` (epoch/ISO) and `Date` to `datetime`, normalized to date-level
- Inner-joined on `date` to create a unified merged dataset (~45K rows across 547 days)
- Engineered features: `win` (binary), `trade_value`, `long_ratio`, `drawdown_proxy`
- Aggregated to daily level and trader level for analysis

### Part B — Analysis (8 Charts)
- **Chart 1:** Bar comparison of Avg PnL, Win Rate, Risk by Fear vs Greed
- **Chart 2:** Leverage distributions, Long/Short ratio, trade frequency by sentiment
- **Chart 3:** Time-series overlay of daily PnL vs Fear/Greed score
- **Chart 4:** Segment comparison (Leverage, Frequency, Winners)
- **Chart 5:** Heatmap — Win Rate by Sentiment × Leverage bucket
- **Chart 6:** PnL distribution (Box + Violin) by sentiment
- **Chart 7:** Behavioral archetypes scatter + PnL comparison
- **Chart 8:** GBM feature importance for next-day PnL prediction

### Part C — Strategy Rules
1. **Sentiment-Adaptive Leverage Cap** — cap leverage ≤5x on Fear days for non-expert traders
2. **Directional Bias Filter** — warn Casual traders against counter-trend positions
3. **Frequency-Based Size Throttle** — reduce position size for infrequent traders post-extreme-fear

### Bonus
- **Predictive model** — GradientBoostingClassifier predicts next-day PnL bucket using
  sentiment + behavioral features
- **K-Means clustering (k=4)** — identifies 4 behavioral archetypes:
  High-Risk Gamblers, Skilled Active Traders, Conservative Winners, Casual/Breakeven

---

## Key Findings (Quick Reference)

| Finding | Statistical Support |
|---------|---------------------|
| Win rate is significantly higher on Greed days | t-test p = 0.006 |
| High-leverage traders consistently underperform low-leverage traders | Segment avg PnL differential |
| Consistent Winners use lower leverage (~9x) despite having fewer trades | Archetype clustering |
| Sentiment score is a top-3 predictive feature for next-day PnL | GBM feature importance |

---

*Submitted for Primetrade.ai Data Science Internship — Round 0*

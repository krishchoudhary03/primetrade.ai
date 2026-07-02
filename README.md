# Trader Performance vs. Bitcoin Market Sentiment

**Primetrade.ai — Data Science Assignment Submission**

## Objective
Explore the relationship between trader performance (Hyperliquid) and Bitcoin market
sentiment (Fear & Greed Index), uncover hidden patterns, and deliver insights that can
drive smarter trading strategies.

## Repository Structure
```
├── Trader_Sentiment_Analysis.ipynb   # Main analysis notebook (fully executed, charts included)
├── fear_greed_index.csv              # Bitcoin sentiment dataset (source)
├── historical_data.csv               # Hyperliquid trade dataset (source)
├── merged_trades_with_sentiment.csv  # Cleaned, merged dataset used for analysis
├── summary_stats_by_sentiment.csv    # Aggregated metrics per sentiment regime
├── key_numbers.txt                   # Plain-text summary of headline stats
├── figures/                          # All charts exported as standalone PNGs
└── requirements.txt
```

## Approach
1. **Cleaning & Merge** — Trade timestamps normalized to daily granularity and left-joined
   to the daily Fear & Greed classification (6 trades with no matching sentiment date were
   dropped; 211,218 of 211,224 trades retained — 99.997% match rate).
2. **Exploratory Analysis** — Trade volume, PnL, win rate, position sizing, and long/short
   bias broken out by sentiment regime (Extreme Fear → Extreme Greed).
3. **Trader-Level View** — Top-10 traders' PnL decomposed by sentiment regime to check
   whether performance patterns are market-wide or trader-specific.
4. **Correlation Test** — Numeric Fear & Greed score (0–100) regressed against daily
   aggregate PnL to test for a linear relationship.

## Key Findings
| Metric | Extreme Fear | Fear | Neutral | Greed | Extreme Greed |
|---|---|---|---|---|---|
| Avg PnL/trade | $34.5 | $54.3 | $34.3 | $42.7 | $67.9 |
| Avg loss size | -$257.1 | -$156.7 | -$121.7 | -$182.0 | -$119.9 |
| Avg trade size | $5,350 | $7,816 | $4,783 | $5,737 | $3,112 |

- **Non-linear relationship**: profitability doesn't scale monotonically with greed —
  Extreme Greed and Fear are both above-average, Neutral and Extreme Fear lag behind.
- **Extreme Fear is the highest-risk regime**: losing trades are ~2x larger on average
  than in Extreme Greed, despite similar win rates.
- **Sizing behavior is counter-intuitive**: this cohort trades its *largest* average
  size during Fear, not during Greed — contradicting a naive "risk-off in fear" assumption.
- **Weak linear correlation (r ≈ -0.08)** between the raw sentiment score and daily PnL —
  categorical regime effects matter more than the score's magnitude for this dataset.
- **Performance is trader-specific**: top performers show very different sentiment-regime
  footprints, implying strategy/style dominates over market mood.

Full charts and code walkthrough are in `Trader_Sentiment_Analysis.ipynb`.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook Trader_Sentiment_Analysis.ipynb
```

## Tools
Python, pandas, numpy, matplotlib, seaborn, Jupyter

## Author
Krish Choudhary

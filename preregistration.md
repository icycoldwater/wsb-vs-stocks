# Pre-registration
Date: [today]  |  Authors: Aiden, Nolan

## Primary test
[Pick ONE, e.g.:]
Does sentiment from r/stocks predict next-day cross-sectional
returns better than sentiment from r/wallstreetbets, over
2025-01 to 2026-01?

## Secondary / exploratory
- High vs low engagement split within each subreddit
- The 2x2 interaction
(These are exploratory. Any finding here needs replication.)

## Decisions fixed in advance
- Window: 2025-01-01 to 2026-01-31, both subreddits
- Sentiment: FinBERT, 2-class, confidence threshold ≥ [0.80]
- Engagement split: top vs bottom quintile, ranked within
  subreddit and within week
- Signal→trade gap: 48h (T → T+2 open). T+1 run as robustness only
- Universe: tickers with ≥ [N] mentions that day
- Primary statistic: mean daily information coefficient,
  bootstrap 95% CI
- Benchmarks: (a) buy-and-hold S&P, (b) equal-weight all
  mentioned tickers, sentiment ignored

## What would count as a null result
[e.g. IC confidence interval spanning zero for both subreddits]

# WSB vs r/stocks: Does the crowd's sentiment predict returns?

One-line summary: [fill in at the end — the actual finding]

## Question
Does sentiment from r/wallstreetbets (hype crowd) predict
next-day stock returns differently than r/stocks (analytical
crowd), over Jan 2025 – Jan 2026?

Secondary: does engagement level (upvoted vs ignored posts)
change how predictive sentiment is?

See PREREGISTRATION.md — written before results existed.

## Findings
[Fill in. State the null plainly if that's what you got.]

## Data
- Source: Arctic Shift dumps, r/wallstreetbets + r/stocks
- Window: 2025-01-01 to 2026-01-31
- Prices: yfinance, daily
- N posts: [WSB: x, r/stocks: y] after filtering

Dumps are not in the repo. Download from [link] and place in `data/`.

## Method
1. Sentiment: FinBERT, 2-class, confidence ≥ [x]
2. Hand-validated accuracy: WSB [x]%, r/stocks [y]%,
   inter-rater agreement [z]%
3. Ticker extraction: cashtags + all-caps matching, stopword
   list in `config/`
4. Engagement split: top vs bottom quintile, ranked within
   subreddit and within week
5. Signal → trade gap: 48h (T → T+2 open)
6. Primary statistic: mean daily information coefficient,
   bootstrap 95% CI

## Benchmarks
- Buy-and-hold S&P 500
- Equal-weight all mentioned tickers, sentiment ignored

## Limitations
- Single market regime (one year, mostly rising market)
- FinBERT accuracy differs by subreddit — see above
- Mention concentration: top 5 tickers = [x]% of WSB mentions
- [others as you find them]

## Reproducing
```bash
pip install -r requirements.txt
cp .env.example .env    # add your Reddit credentials
python src/run_sentiment.py
jupyter notebook notebooks/analysis.ipynb
```

## Repo layout
src/ — pipeline  ·  notebooks/ — analysis  ·  labels/ — hand-labelled samples

## Authors
Aiden, Nolan

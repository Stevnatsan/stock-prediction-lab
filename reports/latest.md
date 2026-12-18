# Stock prediction lab: latest report

Generated 2026-12-18 01:30 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | TSLA | **69.9%** | **Buy at open** | 57.3% | **Outperform** | 39 | positive (+0.11) | neutral (+0.00) |
| 2 | XOM | **65.3%** | **Buy at open** | 46.8% | – | 29 | positive (+0.12) | positive (+0.12) |
| 3 | AAPL | **64.6%** | **Buy at open** | 45.1% | – | 29 | positive (+0.20) | neutral (-0.00) |
| 4 | UNH | **57.4%** | Stay out | 54.3% | **Outperform** | 35 | positive (+0.13) | neutral (+0.04) |
| 5 | AMZN | **51.8%** | Stay out | 44.0% | – | 51 | positive (+0.20) | neutral (-0.02) |
| 6 | NVDA | **51.5%** | Stay out | 44.2% | – | 84 | positive (+0.10) | negative (-0.07) |
| 7 | JPM | **49.7%** | Stay out | 42.8% | – | 34 | positive (+0.10) | positive (+0.13) |
| 8 | GOOGL | **35.6%** | Stay out | 43.3% | – | 54 | positive (+0.17) | positive (+0.06) |
| 9 | META | **34.4%** | Stay out | 22.1% | – | 40 | positive (+0.20) | positive (+0.17) |
| 10 | MSFT | **32.1%** | Stay out | 23.3% | – | 43 | positive (+0.28) | positive (+0.07) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 63.2% | 63.1% | 64.6% | 45.1% | 51.2% | 49.2% | 57.2% | 47.1% |
| AMZN | 50.4% | 49.9% | 51.8% | 44.0% | 56.0% | 49.7% | 53.0% | 46.8% |
| GOOGL | 41.1% | 35.3% | 35.6% | 43.3% | 49.6% | 49.2% | 42.5% | 46.2% |
| JPM | 46.3% | 47.4% | 49.7% | 42.8% | 52.7% | 50.1% | 50.0% | 46.4% |
| META | 37.8% | 32.1% | 34.4% | 22.1% | 48.5% | 49.2% | 40.3% | 35.6% |
| MSFT | 37.5% | 29.6% | 32.1% | 23.3% | 49.7% | 49.6% | 39.6% | 36.4% |
| NVDA | 51.6% | 51.9% | 51.5% | 44.2% | 44.5% | 49.2% | 48.2% | 46.7% |
| TSLA | 67.0% | 70.1% | 69.9% | 57.3% | 43.0% | 49.2% | 56.5% | 53.3% |
| UNH | 58.3% | 57.2% | 57.4% | 54.3% | 53.0% | 50.1% | 55.1% | 52.2% |
| XOM | 65.3% | 65.1% | 65.3% | 46.8% | 54.5% | 50.6% | 59.8% | 48.7% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 570 | **50.7%** | 46.6%–54.8% | 44.7% | 51.6% | no | 0.2527 |
| Live, logistic, all sources (VADER) | 570 | **52.3%** | 48.2%–56.4% | 44.7% | 51.6% | no | 0.2542 |
| Live, logistic, all sources (FinBERT) | 570 | **53.0%** | 48.9%–57.1% | 44.7% | 51.6% | no | 0.2536 |
| Live, gradient boosting | 570 | **49.1%** | 45.0%–53.2% | 44.7% | 51.6% | no | 0.2550 |
| Live, ensemble | 570 | **50.9%** | 46.8%–55.0% | 44.7% | 51.6% | no | 0.2516 |
| Historical replay, logistic, price only | 10,368 | **50.9%** | 50.0%–51.9% | 52.2% | 49.7% | no | 0.2524 |
| Historical replay, logistic, all sources (VADER) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, gradient boosting | 9,778 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,778 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 570 | **54.7%** | 50.7%–58.8% | 45.4% | 48.2% | within noise | 0.2517 |
| Live, gradient boosting | 570 | **52.3%** | 48.2%–56.4% | 45.4% | 48.2% | no | 0.2490 |
| Live, ensemble | 570 | **54.6%** | 50.5%–58.6% | 45.4% | 48.2% | within noise | 0.2482 |
| Historical replay, logistic, all sources (VADER) | 10,368 | **51.3%** | 50.4%–52.3% | 50.4% | 49.8% | within noise | 0.2542 |
| Historical replay, gradient boosting | 9,778 | **50.6%** | 49.6%–51.6% | 50.5% | 49.9% | within noise | 0.2544 |
| Historical replay, ensemble | 9,778 | **51.1%** | 50.2%–52.1% | 50.5% | 49.9% | within noise | 0.2520 |

*Brier* is the mean squared error of the probabilities (lower is better; always saying 50% scores 0.25).

![Rolling accuracy](rolling_accuracy.png)

## Calibration

Predictions grouped by confidence. For an honest model, the share that happened matches the prediction: of all the "55–60%" calls, about 57% should come true. *Average gap* is the weighted average distance between the two (expected calibration error). Uses live predictions once a model has 300, before that all scored ones.

**Up or down?**

| Predicted | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble |
|---|---|---|---|---|---|
| under 40% | 43.8% (n=32) | 43.2% (n=88) | 43.8% (n=89) | 44.4% (n=9) | 38.1% (n=21) |
| 40–45% | 47.9% (n=73) | 44.0% (n=91) | 40.0% (n=90) | 34.4% (n=64) | 34.6% (n=78) |
| 45–48% | 39.8% (n=88) | 41.0% (n=61) | 45.6% (n=68) | 55.4% (n=83) | 48.9% (n=94) |
| 48–50% | 42.9% (n=63) | 40.8% (n=49) | 39.7% (n=58) | 42.0% (n=81) | 47.4% (n=76) |
| 50–52% | 47.9% (n=71) | 45.8% (n=48) | 50.0% (n=34) | 46.9% (n=96) | 42.2% (n=83) |
| 52–55% | 43.0% (n=128) | 38.5% (n=78) | 45.9% (n=74) | 45.0% (n=109) | 51.9% (n=106) |
| 55–60% | 52.3% (n=86) | 53.3% (n=90) | 46.1% (n=89) | 42.9% (n=84) | 44.0% (n=84) |
| 60% or more | 34.5% (n=29) | 49.2% (n=65) | 50.0% (n=68) | 43.2% (n=44) | 39.3% (n=28) |
| **Average gap** | **7.8 pts** | **7.9 pts** | **7.6 pts** | **9.3 pts** | **6.5 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 41.2% (n=85) | – | 46.7% (n=15) |
| 40–45% | 39.8% (n=103) | 0.0% (n=1) | 38.8% (n=80) |
| 45–48% | 42.6% (n=61) | 34.0% (n=47) | 40.5% (n=121) |
| 48–50% | 42.0% (n=50) | 44.8% (n=223) | 44.7% (n=94) |
| 50–52% | 50.0% (n=52) | 47.8% (n=289) | 48.3% (n=89) |
| 52–55% | 54.3% (n=70) | 50.0% (n=10) | 48.9% (n=92) |
| 55–60% | 41.7% (n=72) | – | 54.7% (n=75) |
| 60% or more | 54.5% (n=77) | – | 25.0% (n=4) |
| **Average gap** | **6.0 pts** | **4.4 pts** | **4.6 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 470 | 46.4% | -0.3% | -1.0% | -0.065 |
| FinBERT | 379 | 49.3% | -0.2% | -0.3% | +0.007 |

The two scorers agree on the direction of the mood on 60% of 580 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 57 | 40.4% | 49.1% | 49.1% | 42.1% | 47.4% | 52.6% |
| AMZN | 57 | 52.6% | 54.4% | 57.9% | 38.6% | 47.4% | 47.4% |
| GOOGL | 57 | 59.6% | 59.6% | 57.9% | 52.6% | 68.4% | 36.8% |
| JPM | 57 | 47.4% | 49.1% | 56.1% | 35.1% | 36.8% | 36.8% |
| META | 57 | 50.9% | 57.9% | 56.1% | 57.9% | 56.1% | 43.9% |
| MSFT | 57 | 42.1% | 49.1% | 49.1% | 57.9% | 43.9% | 43.9% |
| NVDA | 57 | 54.4% | 56.1% | 56.1% | 54.4% | 56.1% | 31.6% |
| TSLA | 57 | 52.6% | 54.4% | 54.4% | 45.6% | 52.6% | 52.6% |
| UNH | 57 | 52.6% | 42.1% | 40.4% | 54.4% | 45.6% | 47.4% |
| XOM | 57 | 54.4% | 50.9% | 52.6% | 52.6% | 54.4% | 54.4% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 57 | 57.9% | 45.6% | 61.4% | 59.6% |
| AMZN | 57 | 54.4% | 54.4% | 54.4% | 50.9% |
| GOOGL | 57 | 54.4% | 54.4% | 52.6% | 40.4% |
| JPM | 57 | 45.6% | 52.6% | 43.9% | 40.4% |
| META | 57 | 54.4% | 45.6% | 50.9% | 36.8% |
| MSFT | 57 | 54.4% | 47.4% | 54.4% | 42.1% |
| NVDA | 57 | 52.6% | 47.4% | 52.6% | 33.3% |
| TSLA | 57 | 52.6% | 63.2% | 54.4% | 52.6% |
| UNH | 57 | 59.6% | 57.9% | 59.6% | 43.9% |
| XOM | 57 | 61.4% | 54.4% | 61.4% | 54.4% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,094 | +18.4% | +4.0% | 0.29 | 50.2% |
| Top 3 by logistic, all sources (VADER) | 1,094 | +12.5% | +2.8% | 0.24 | 49.9% |
| Top 3 by logistic, all sources (FinBERT) | 1,094 | +14.5% | +3.2% | 0.26 | 49.8% |
| Top 3 by gradient boosting | 1,035 | +43.6% | +9.2% | 0.54 | 36.4% |
| Top 3 by ensemble | 1,035 | -1.6% | -0.4% | 0.08 | 45.5% |
| Buy every stock, every session | 1,094 | -19.2% | -4.8% | -0.19 | 51.8% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,094 | -29.8% | -7.8% | -0.49 | 46.8% |
| Top 3 by gradient boosting | 1,035 | -42.8% | -12.7% | -0.79 | 38.2% |
| Top 3 by ensemble | 1,035 | -18.3% | -4.8% | -0.23 | 46.2% |
| Every stock minus SPY | 1,094 | -58.6% | -18.4% | -2.64 | 41.7% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7762 |  |
| earnings | 10 | 0 | 400 |  |
| finbert | 10 | 0 | 633 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 9 | 1 | 900 | HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=AAPL+stock&hl=en-US&gl=US&ceid=US:en |
| macro_yahoo | 1 | 0 | 1090 |  |
| major_news | 9 | 1 | 900 | HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=%28jpm+OR+jpmorgan%29+%28site%3Areuters.com+OR+site%3Abloomberg.com+OR+site%3Acnbc.com+OR+site%3Awsj.com+OR |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11957 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 182 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-17 | 0 | 8 | 29 |
| MSFT | ok | 2026-12-17 | 0 | 8 | 43 |
| NVDA | ok | 2026-12-17 | 0 | 8 | 84 |
| AMZN | ok | 2026-12-17 | 0 | 8 | 51 |
| GOOGL | ok | 2026-12-17 | 0 | 8 | 54 |
| META | ok | 2026-12-17 | 0 | 8 | 40 |
| TSLA | ok | 2026-12-17 | 0 | 8 | 39 |
| JPM | ok | 2026-12-17 | 0 | 8 | 34 |
| XOM | ok | 2026-12-17 | 0 | 8 | 29 |
| UNH | ok | 2026-12-17 | 0 | 8 | 35 |

---

Educational project. Not financial advice.

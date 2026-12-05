# Stock prediction lab: latest report

Generated 2026-12-05 09:01 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | XOM | **52.9%** | **Buy at open** | 46.4% | – | 11 | positive (+0.30) | positive (+0.33) |
| 2 | AMZN | **52.3%** | **Buy at open** | 61.0% | **Outperform** | 40 | positive (+0.14) | negative (-0.05) |
| 3 | AAPL | **48.9%** | Stay out | 56.3% | **Outperform** | 61 | neutral (+0.03) | neutral (-0.04) |
| 4 | UNH | **44.8%** | Stay out | 39.3% | – | 15 | positive (+0.34) | positive (+0.28) |
| 5 | JPM | **43.4%** | Stay out | 49.6% | – | 20 | positive (+0.06) | neutral (+0.04) |
| 6 | TSLA | **40.6%** | Stay out | 49.2% | – | 37 | positive (+0.10) | neutral (-0.03) |
| 7 | MSFT | **39.8%** | Stay out | 36.2% | – | 48 | neutral (+0.03) | negative (-0.27) |
| 8 | GOOGL | **38.4%** | Stay out | 34.6% | – | 40 | neutral (-0.03) | neutral (-0.04) |
| 9 | META | **36.9%** | Stay out | 49.6% | – | 31 | neutral (+0.03) | positive (+0.13) |
| 10 | NVDA | **23.1%** | Stay out | 20.8% | – | 89 | negative (-0.14) | negative (-0.56) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 52.6% | 51.5% | 48.9% | 56.3% | 54.1% | 50.2% | 52.8% | 53.2% |
| AMZN | 53.0% | 53.4% | 52.3% | 61.0% | 51.7% | 50.2% | 52.5% | 55.6% |
| GOOGL | 43.3% | 35.7% | 38.4% | 34.6% | 54.4% | 50.4% | 45.1% | 42.5% |
| JPM | 49.2% | 42.4% | 43.4% | 49.6% | 53.3% | 50.2% | 47.8% | 49.9% |
| META | 51.3% | 38.6% | 36.9% | 49.6% | 53.3% | 50.2% | 45.9% | 49.9% |
| MSFT | 45.9% | 40.5% | 39.8% | 36.2% | 54.0% | 50.2% | 47.2% | 43.2% |
| NVDA | 35.8% | 23.6% | 23.1% | 20.8% | 60.8% | 50.2% | 42.2% | 35.5% |
| TSLA | 47.8% | 40.3% | 40.6% | 49.2% | 53.3% | 48.8% | 46.8% | 49.0% |
| UNH | 46.7% | 46.6% | 44.8% | 39.3% | 54.1% | 49.9% | 50.3% | 44.6% |
| XOM | 54.7% | 53.2% | 52.9% | 46.4% | 56.3% | 50.7% | 54.7% | 48.5% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 490 | **50.0%** | 45.6%–54.4% | 45.3% | 51.6% | no | 0.2518 |
| Live, logistic, all sources (VADER) | 490 | **53.9%** | 49.5%–58.3% | 45.3% | 51.6% | no | 0.2512 |
| Live, logistic, all sources (FinBERT) | 490 | **54.5%** | 50.1%–58.9% | 45.3% | 51.6% | no | 0.2507 |
| Live, gradient boosting | 490 | **51.0%** | 46.6%–55.4% | 45.3% | 51.6% | no | 0.2503 |
| Live, ensemble | 490 | **53.3%** | 48.8%–57.7% | 45.3% | 51.6% | no | 0.2479 |
| Historical replay, logistic, price only | 10,358 | **50.9%** | 50.0%–51.9% | 52.2% | 49.8% | no | 0.2523 |
| Historical replay, logistic, all sources (VADER) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, gradient boosting | 9,768 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,768 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 490 | **54.3%** | 49.9%–58.7% | 45.5% | 48.4% | no | 0.2531 |
| Live, gradient boosting | 490 | **52.4%** | 48.0%–56.9% | 45.5% | 48.4% | no | 0.2492 |
| Live, ensemble | 490 | **54.3%** | 49.9%–58.7% | 45.5% | 48.4% | no | 0.2491 |
| Historical replay, logistic, all sources (VADER) | 10,358 | **51.4%** | 50.4%–52.3% | 50.4% | 49.8% | yes | 0.2542 |
| Historical replay, gradient boosting | 9,768 | **50.6%** | 49.6%–51.6% | 50.5% | 49.9% | within noise | 0.2544 |
| Historical replay, ensemble | 9,768 | **51.2%** | 50.2%–52.2% | 50.5% | 49.9% | within noise | 0.2520 |

*Brier* is the mean squared error of the probabilities (lower is better; always saying 50% scores 0.25).

![Rolling accuracy](rolling_accuracy.png)

## Calibration

Predictions grouped by confidence. For an honest model, the share that happened matches the prediction: of all the "55–60%" calls, about 57% should come true. *Average gap* is the weighted average distance between the two (expected calibration error). Uses live predictions once a model has 300, before that all scored ones.

**Up or down?**

| Predicted | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble |
|---|---|---|---|---|---|
| under 40% | 37.5% (n=24) | 41.7% (n=72) | 40.8% (n=76) | 44.4% (n=9) | 33.3% (n=18) |
| 40–45% | 45.2% (n=62) | 44.4% (n=81) | 41.6% (n=77) | 28.1% (n=57) | 31.9% (n=72) |
| 45–48% | 43.1% (n=72) | 39.3% (n=56) | 46.0% (n=63) | 53.9% (n=76) | 47.4% (n=76) |
| 48–50% | 49.1% (n=55) | 40.0% (n=45) | 36.7% (n=49) | 44.3% (n=70) | 47.8% (n=69) |
| 50–52% | 47.6% (n=63) | 50.0% (n=40) | 54.8% (n=31) | 47.7% (n=88) | 42.9% (n=77) |
| 52–55% | 41.8% (n=110) | 39.1% (n=64) | 47.5% (n=61) | 40.7% (n=86) | 54.0% (n=87) |
| 55–60% | 53.9% (n=76) | 53.9% (n=76) | 47.3% (n=74) | 49.3% (n=71) | 48.5% (n=68) |
| 60% or more | 35.7% (n=28) | 53.6% (n=56) | 52.5% (n=59) | 54.5% (n=33) | 47.8% (n=23) |
| **Average gap** | **6.1 pts** | **6.9 pts** | **6.5 pts** | **8.2 pts** | **5.2 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 41.4% (n=70) | – | 46.2% (n=13) |
| 40–45% | 40.2% (n=92) | 0.0% (n=1) | 39.7% (n=68) |
| 45–48% | 43.6% (n=55) | 34.9% (n=43) | 40.6% (n=106) |
| 48–50% | 42.5% (n=40) | 44.7% (n=188) | 44.9% (n=78) |
| 50–52% | 51.2% (n=43) | 48.2% (n=251) | 50.6% (n=79) |
| 52–55% | 54.8% (n=62) | 42.9% (n=7) | 49.4% (n=79) |
| 55–60% | 43.8% (n=64) | – | 50.8% (n=63) |
| 60% or more | 50.0% (n=64) | – | 25.0% (n=4) |
| **Average gap** | **6.2 pts** | **4.3 pts** | **4.6 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 410 | 48.0% | -0.3% | -1.4% | -0.041 |
| FinBERT | 326 | 49.7% | -0.2% | -0.3% | +0.024 |

The two scorers agree on the direction of the mood on 62% of 500 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 49 | 40.8% | 51.0% | 53.1% | 38.8% | 49.0% | 55.1% |
| AMZN | 49 | 53.1% | 57.1% | 57.1% | 40.8% | 46.9% | 46.9% |
| GOOGL | 49 | 59.2% | 59.2% | 57.1% | 57.1% | 71.4% | 38.8% |
| JPM | 49 | 44.9% | 49.0% | 57.1% | 36.7% | 38.8% | 36.7% |
| META | 49 | 44.9% | 59.2% | 57.1% | 57.1% | 57.1% | 42.9% |
| MSFT | 49 | 42.9% | 51.0% | 51.0% | 59.2% | 44.9% | 42.9% |
| NVDA | 49 | 55.1% | 57.1% | 57.1% | 55.1% | 61.2% | 28.6% |
| TSLA | 49 | 51.0% | 55.1% | 55.1% | 51.0% | 53.1% | 53.1% |
| UNH | 49 | 51.0% | 44.9% | 42.9% | 59.2% | 53.1% | 51.0% |
| XOM | 49 | 57.1% | 55.1% | 57.1% | 55.1% | 57.1% | 57.1% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 49 | 59.2% | 44.9% | 63.3% | 61.2% |
| AMZN | 49 | 51.0% | 51.0% | 51.0% | 49.0% |
| GOOGL | 49 | 55.1% | 57.1% | 53.1% | 40.8% |
| JPM | 49 | 42.9% | 57.1% | 42.9% | 40.8% |
| META | 49 | 53.1% | 42.9% | 49.0% | 36.7% |
| MSFT | 49 | 55.1% | 49.0% | 55.1% | 42.9% |
| NVDA | 49 | 57.1% | 46.9% | 57.1% | 30.6% |
| TSLA | 49 | 51.0% | 63.3% | 53.1% | 53.1% |
| UNH | 49 | 57.1% | 55.1% | 57.1% | 44.9% |
| XOM | 49 | 61.2% | 57.1% | 61.2% | 55.1% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,085 | +22.9% | +4.9% | 0.33 | 50.4% |
| Top 3 by logistic, all sources (VADER) | 1,085 | +18.6% | +4.0% | 0.30 | 50.1% |
| Top 3 by logistic, all sources (FinBERT) | 1,085 | +19.2% | +4.2% | 0.31 | 50.0% |
| Top 3 by gradient boosting | 1,026 | +48.6% | +10.2% | 0.60 | 36.7% |
| Top 3 by ensemble | 1,026 | +4.6% | +1.1% | 0.15 | 45.8% |
| Buy every stock, every session | 1,085 | -16.4% | -4.1% | -0.14 | 51.9% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,085 | -28.7% | -7.5% | -0.47 | 46.7% |
| Top 3 by gradient boosting | 1,026 | -43.6% | -13.1% | -0.82 | 38.3% |
| Top 3 by ensemble | 1,026 | -17.4% | -4.6% | -0.22 | 46.1% |
| Every stock minus SPY | 1,085 | -57.9% | -18.2% | -2.61 | 41.8% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7786 |  |
| earnings | 10 | 0 | 500 |  |
| finbert | 10 | 0 | 122 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 9 | 1 | 895 | HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=JPM+stock&hl=en-US&gl=US&ceid=US:en |
| macro_yahoo | 1 | 0 | 1090 |  |
| major_news | 8 | 2 | 800 | HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=%28unh+OR+unitedhealth%29+%28site%3Areuters.com+OR+site%3Abloomberg.com+OR+site%3Acnbc.com+OR+site%3Awsj.co |
| prices | 11 | 0 | 11957 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| yahoo_rss | 10 | 0 | 186 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-04 | 0 | 0 | 0 |
| MSFT | ok | 2026-12-04 | 0 | 0 | 0 |
| NVDA | ok | 2026-12-04 | 0 | 0 | 0 |
| AMZN | ok | 2026-12-04 | 0 | 0 | 0 |
| GOOGL | ok | 2026-12-04 | 0 | 0 | 0 |
| META | ok | 2026-12-04 | 0 | 0 | 0 |
| TSLA | ok | 2026-12-04 | 0 | 0 | 0 |
| JPM | ok | 2026-12-04 | 0 | 0 | 0 |
| XOM | ok | 2026-12-04 | 0 | 0 | 0 |
| UNH | ok | 2026-12-04 | 0 | 0 | 0 |

---

Educational project. Not financial advice.

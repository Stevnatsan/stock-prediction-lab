# Stock prediction lab: latest report

Generated 2026-12-04 01:59 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | AMZN | **60.2%** | **Buy at open** | 53.4% | **Outperform** | 32 | positive (+0.11) | neutral (+0.04) |
| 2 | XOM | **54.1%** | **Buy at open** | 61.6% | **Outperform** | 26 | neutral (+0.05) | positive (+0.17) |
| 3 | GOOGL | **49.0%** | Stay out | 48.9% | – | 43 | neutral (+0.04) | positive (+0.05) |
| 4 | AAPL | **48.6%** | Stay out | 53.7% | **Outperform** | 36 | neutral (-0.03) | negative (-0.11) |
| 5 | JPM | **48.4%** | Stay out | 51.0% | – | 18 | positive (+0.15) | positive (+0.07) |
| 6 | MSFT | **46.0%** | Stay out | 40.4% | – | 44 | positive (+0.14) | neutral (-0.01) |
| 7 | META | **42.0%** | Stay out | 52.8% | – | 40 | positive (+0.10) | negative (-0.06) |
| 8 | UNH | **41.4%** | Stay out | 36.0% | – | 21 | positive (+0.28) | positive (+0.37) |
| 9 | TSLA | **39.5%** | Stay out | 51.1% | – | 31 | neutral (-0.00) | positive (+0.15) |
| 10 | NVDA | **38.2%** | Stay out | 31.6% | – | 81 | negative (-0.07) | negative (-0.26) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 52.9% | 51.1% | 48.6% | 53.7% | 54.5% | 50.8% | 52.8% | 52.2% |
| AMZN | 54.4% | 63.0% | 60.2% | 53.4% | 51.5% | 48.8% | 57.3% | 51.1% |
| GOOGL | 50.7% | 46.6% | 49.0% | 48.9% | 53.3% | 49.7% | 50.0% | 49.3% |
| JPM | 56.6% | 46.3% | 48.4% | 51.0% | 56.0% | 50.2% | 51.2% | 50.6% |
| META | 55.0% | 41.8% | 42.0% | 52.8% | 53.6% | 50.8% | 47.7% | 51.8% |
| MSFT | 55.7% | 46.6% | 46.0% | 40.4% | 55.9% | 51.1% | 51.2% | 45.7% |
| NVDA | 50.0% | 37.4% | 38.2% | 31.6% | 55.2% | 51.1% | 46.3% | 41.3% |
| TSLA | 42.9% | 38.3% | 39.5% | 51.1% | 49.6% | 48.9% | 43.9% | 50.0% |
| UNH | 46.0% | 41.9% | 41.4% | 36.0% | 55.8% | 49.9% | 48.8% | 43.0% |
| XOM | 57.4% | 54.1% | 54.1% | 61.6% | 55.8% | 51.1% | 55.0% | 56.3% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 480 | **50.4%** | 45.9%–54.9% | 46.0% | 51.9% | no | 0.2517 |
| Live, logistic, all sources (VADER) | 480 | **53.3%** | 48.9%–57.8% | 46.0% | 51.9% | no | 0.2520 |
| Live, logistic, all sources (FinBERT) | 480 | **53.8%** | 49.3%–58.2% | 46.0% | 51.9% | no | 0.2514 |
| Live, gradient boosting | 480 | **51.7%** | 47.2%–56.1% | 46.0% | 51.9% | no | 0.2497 |
| Live, ensemble | 480 | **53.1%** | 48.7%–57.6% | 46.0% | 51.9% | no | 0.2479 |
| Historical replay, logistic, price only | 10,358 | **50.9%** | 50.0%–51.9% | 52.2% | 49.8% | no | 0.2523 |
| Historical replay, logistic, all sources (VADER) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, gradient boosting | 9,768 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,768 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 480 | **54.2%** | 49.7%–58.6% | 46.0% | 48.3% | within noise | 0.2540 |
| Live, gradient boosting | 480 | **52.7%** | 48.2%–57.2% | 46.0% | 48.3% | no | 0.2492 |
| Live, ensemble | 480 | **54.0%** | 49.5%–58.4% | 46.0% | 48.3% | no | 0.2495 |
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
| under 40% | 37.5% (n=24) | 42.9% (n=70) | 41.9% (n=74) | 44.4% (n=9) | 33.3% (n=18) |
| 40–45% | 45.9% (n=61) | 45.6% (n=79) | 42.7% (n=75) | 28.1% (n=57) | 32.4% (n=71) |
| 45–48% | 43.7% (n=71) | 41.5% (n=53) | 46.8% (n=62) | 53.9% (n=76) | 48.6% (n=74) |
| 48–50% | 49.1% (n=55) | 40.0% (n=45) | 39.1% (n=46) | 44.9% (n=69) | 49.3% (n=67) |
| 50–52% | 49.2% (n=61) | 51.3% (n=39) | 54.8% (n=31) | 48.3% (n=87) | 44.0% (n=75) |
| 52–55% | 43.0% (n=107) | 38.1% (n=63) | 46.7% (n=60) | 42.2% (n=83) | 54.1% (n=85) |
| 55–60% | 54.8% (n=73) | 53.9% (n=76) | 47.3% (n=74) | 51.5% (n=66) | 49.3% (n=67) |
| 60% or more | 35.7% (n=28) | 54.5% (n=55) | 53.4% (n=58) | 54.5% (n=33) | 47.8% (n=23) |
| **Average gap** | **5.5 pts** | **7.0 pts** | **6.2 pts** | **7.4 pts** | **5.0 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 42.6% (n=68) | – | 46.2% (n=13) |
| 40–45% | 40.7% (n=91) | 0.0% (n=1) | 40.9% (n=66) |
| 45–48% | 43.6% (n=55) | 34.9% (n=43) | 41.0% (n=105) |
| 48–50% | 43.6% (n=39) | 45.1% (n=184) | 46.1% (n=76) |
| 50–52% | 53.7% (n=41) | 49.0% (n=245) | 51.3% (n=76) |
| 52–55% | 55.9% (n=59) | 42.9% (n=7) | 50.0% (n=78) |
| 55–60% | 43.8% (n=64) | – | 50.0% (n=62) |
| 60% or more | 49.2% (n=63) | – | 25.0% (n=4) |
| **Average gap** | **6.7 pts** | **3.8 pts** | **4.1 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 404 | 48.5% | -0.2% | -1.4% | -0.040 |
| FinBERT | 318 | 49.7% | -0.2% | -0.3% | +0.026 |

The two scorers agree on the direction of the mood on 62% of 490 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 48 | 41.7% | 52.1% | 52.1% | 39.6% | 50.0% | 56.2% |
| AMZN | 48 | 54.2% | 58.3% | 58.3% | 41.7% | 47.9% | 47.9% |
| GOOGL | 48 | 60.4% | 58.3% | 56.2% | 58.3% | 70.8% | 39.6% |
| JPM | 48 | 45.8% | 47.9% | 56.2% | 37.5% | 39.6% | 37.5% |
| META | 48 | 45.8% | 58.3% | 56.2% | 58.3% | 56.2% | 43.8% |
| MSFT | 48 | 43.8% | 50.0% | 50.0% | 60.4% | 45.8% | 43.8% |
| NVDA | 48 | 56.2% | 56.2% | 56.2% | 56.2% | 60.4% | 29.2% |
| TSLA | 48 | 50.0% | 54.2% | 54.2% | 50.0% | 52.1% | 54.2% |
| UNH | 48 | 50.0% | 43.8% | 41.7% | 60.4% | 52.1% | 52.1% |
| XOM | 48 | 56.2% | 54.2% | 56.2% | 54.2% | 56.2% | 56.2% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 48 | 60.4% | 45.8% | 64.6% | 62.5% |
| AMZN | 48 | 50.0% | 52.1% | 50.0% | 47.9% |
| GOOGL | 48 | 54.2% | 56.2% | 52.1% | 41.7% |
| JPM | 48 | 43.8% | 58.3% | 43.8% | 41.7% |
| META | 48 | 54.2% | 43.8% | 50.0% | 37.5% |
| MSFT | 48 | 54.2% | 50.0% | 54.2% | 43.8% |
| NVDA | 48 | 56.2% | 47.9% | 56.2% | 31.2% |
| TSLA | 48 | 52.1% | 62.5% | 52.1% | 54.2% |
| UNH | 48 | 56.2% | 54.2% | 56.2% | 45.8% |
| XOM | 48 | 60.4% | 56.2% | 60.4% | 54.2% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,084 | +24.1% | +5.2% | 0.35 | 50.5% |
| Top 3 by logistic, all sources (VADER) | 1,084 | +18.9% | +4.1% | 0.30 | 50.2% |
| Top 3 by logistic, all sources (FinBERT) | 1,084 | +19.5% | +4.2% | 0.31 | 50.1% |
| Top 3 by gradient boosting | 1,025 | +53.3% | +11.1% | 0.63 | 36.9% |
| Top 3 by ensemble | 1,025 | +5.2% | +1.2% | 0.16 | 45.9% |
| Buy every stock, every session | 1,084 | -15.3% | -3.8% | -0.13 | 51.9% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,084 | -28.8% | -7.6% | -0.48 | 46.7% |
| Top 3 by gradient boosting | 1,025 | -43.6% | -13.1% | -0.82 | 38.3% |
| Top 3 by ensemble | 1,025 | -17.6% | -4.6% | -0.22 | 46.0% |
| Every stock minus SPY | 1,084 | -57.7% | -18.1% | -2.60 | 41.8% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7786 |  |
| earnings | 10 | 0 | 500 |  |
| finbert | 10 | 0 | 416 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 9 | 1 | 897 | HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=JPM+stock&hl=en-US&gl=US&ceid=US:en |
| macro_yahoo | 1 | 0 | 1090 |  |
| major_news | 10 | 0 | 1000 |  |
| prices | 11 | 0 | 11957 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| yahoo_rss | 10 | 0 | 167 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-03 | 0 | 0 | 0 |
| MSFT | ok | 2026-12-03 | 0 | 0 | 0 |
| NVDA | ok | 2026-12-03 | 0 | 0 | 0 |
| AMZN | ok | 2026-12-03 | 0 | 0 | 0 |
| GOOGL | ok | 2026-12-03 | 0 | 0 | 0 |
| META | ok | 2026-12-03 | 0 | 0 | 0 |
| TSLA | ok | 2026-12-03 | 0 | 0 | 0 |
| JPM | ok | 2026-12-03 | 0 | 0 | 0 |
| XOM | ok | 2026-12-03 | 0 | 0 | 0 |
| UNH | ok | 2026-12-03 | 0 | 0 | 0 |

---

Educational project. Not financial advice.

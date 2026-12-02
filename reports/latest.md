# Stock prediction lab: latest report

Generated 2026-12-02 17:28 UTC.

## Next-session calls

No open calls right now. New ones are made after each US market close.

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 470 | **51.1%** | 46.5%–55.6% | 45.5% | 52.1% | no | 0.2510 |
| Live, logistic, all sources (VADER) | 470 | **53.6%** | 49.1%–58.1% | 45.5% | 52.1% | no | 0.2508 |
| Live, logistic, all sources (FinBERT) | 470 | **54.0%** | 49.5%–58.5% | 45.5% | 52.1% | no | 0.2504 |
| Live, gradient boosting | 470 | **51.7%** | 47.2%–56.2% | 45.5% | 52.1% | no | 0.2497 |
| Live, ensemble | 470 | **53.4%** | 48.9%–57.9% | 45.5% | 52.1% | no | 0.2474 |
| Historical replay, logistic, price only | 10,348 | **51.0%** | 50.0%–51.9% | 52.2% | 49.8% | no | 0.2523 |
| Historical replay, logistic, all sources (VADER) | 10,348 | **50.4%** | 49.4%–51.4% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,348 | **50.4%** | 49.4%–51.4% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, gradient boosting | 9,758 | **50.1%** | 49.1%–51.1% | 52.4% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,758 | **51.5%** | 50.5%–52.5% | 52.4% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 470 | **54.3%** | 49.8%–58.8% | 46.4% | 48.1% | within noise | 0.2537 |
| Live, gradient boosting | 470 | **52.6%** | 48.0%–57.1% | 46.4% | 48.1% | no | 0.2491 |
| Live, ensemble | 470 | **54.0%** | 49.5%–58.5% | 46.4% | 48.1% | within noise | 0.2493 |
| Historical replay, logistic, all sources (VADER) | 10,348 | **51.4%** | 50.4%–52.3% | 50.4% | 49.8% | within noise | 0.2542 |
| Historical replay, gradient boosting | 9,758 | **50.6%** | 49.6%–51.6% | 50.5% | 49.9% | within noise | 0.2544 |
| Historical replay, ensemble | 9,758 | **51.2%** | 50.2%–52.2% | 50.5% | 49.9% | within noise | 0.2520 |

*Brier* is the mean squared error of the probabilities (lower is better; always saying 50% scores 0.25).

![Rolling accuracy](rolling_accuracy.png)

## Calibration

Predictions grouped by confidence. For an honest model, the share that happened matches the prediction: of all the "55–60%" calls, about 57% should come true. *Average gap* is the weighted average distance between the two (expected calibration error). Uses live predictions once a model has 300, before that all scored ones.

**Up or down?**

| Predicted | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble |
|---|---|---|---|---|---|
| under 40% | 37.5% (n=24) | 41.2% (n=68) | 40.3% (n=72) | 44.4% (n=9) | 33.3% (n=18) |
| 40–45% | 44.1% (n=59) | 43.4% (n=76) | 41.1% (n=73) | 28.1% (n=57) | 29.4% (n=68) |
| 45–48% | 41.2% (n=68) | 43.1% (n=51) | 47.5% (n=59) | 52.7% (n=74) | 47.2% (n=72) |
| 48–50% | 49.1% (n=55) | 40.0% (n=45) | 39.1% (n=46) | 44.8% (n=67) | 50.8% (n=65) |
| 50–52% | 48.3% (n=60) | 52.6% (n=38) | 54.8% (n=31) | 47.6% (n=84) | 43.8% (n=73) |
| 52–55% | 43.3% (n=104) | 37.1% (n=62) | 45.6% (n=57) | 41.2% (n=80) | 53.6% (n=84) |
| 55–60% | 55.6% (n=72) | 53.3% (n=75) | 47.3% (n=74) | 51.5% (n=66) | 49.3% (n=67) |
| 60% or more | 35.7% (n=28) | 54.5% (n=55) | 53.4% (n=58) | 54.5% (n=33) | 47.8% (n=23) |
| **Average gap** | **5.6 pts** | **6.6 pts** | **6.4 pts** | **7.6 pts** | **5.4 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 42.4% (n=66) | – | 41.7% (n=12) |
| 40–45% | 41.6% (n=89) | 0.0% (n=1) | 41.5% (n=65) |
| 45–48% | 42.6% (n=54) | 34.9% (n=43) | 41.2% (n=102) |
| 48–50% | 44.7% (n=38) | 45.9% (n=181) | 46.7% (n=75) |
| 50–52% | 55.3% (n=38) | 49.2% (n=238) | 52.8% (n=72) |
| 52–55% | 56.9% (n=58) | 42.9% (n=7) | 50.0% (n=78) |
| 55–60% | 43.8% (n=64) | – | 50.0% (n=62) |
| 60% or more | 49.2% (n=63) | – | 25.0% (n=4) |
| **Average gap** | **6.8 pts** | **3.4 pts** | **4.0 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 395 | 48.4% | -0.2% | -1.7% | -0.033 |
| FinBERT | 313 | 49.2% | -0.2% | -0.3% | +0.024 |

The two scorers agree on the direction of the mood on 62% of 470 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 47 | 42.6% | 53.2% | 53.2% | 40.4% | 51.1% | 57.4% |
| AMZN | 47 | 55.3% | 57.4% | 57.4% | 42.6% | 46.8% | 46.8% |
| GOOGL | 47 | 61.7% | 59.6% | 57.4% | 57.4% | 72.3% | 38.3% |
| JPM | 47 | 44.7% | 48.9% | 57.4% | 36.2% | 40.4% | 36.2% |
| META | 47 | 46.8% | 57.4% | 55.3% | 57.4% | 55.3% | 44.7% |
| MSFT | 47 | 44.7% | 48.9% | 48.9% | 61.7% | 44.7% | 44.7% |
| NVDA | 47 | 57.4% | 57.4% | 57.4% | 55.3% | 61.7% | 27.7% |
| TSLA | 47 | 51.1% | 55.3% | 55.3% | 51.1% | 53.2% | 53.2% |
| UNH | 47 | 51.1% | 44.7% | 42.6% | 61.7% | 53.2% | 51.1% |
| XOM | 47 | 55.3% | 53.2% | 55.3% | 53.2% | 55.3% | 55.3% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 47 | 61.7% | 46.8% | 66.0% | 63.8% |
| AMZN | 47 | 48.9% | 53.2% | 48.9% | 48.9% |
| GOOGL | 47 | 53.2% | 57.4% | 51.1% | 42.6% |
| JPM | 47 | 42.6% | 57.4% | 42.6% | 40.4% |
| META | 47 | 55.3% | 42.6% | 51.1% | 38.3% |
| MSFT | 47 | 53.2% | 51.1% | 53.2% | 44.7% |
| NVDA | 47 | 57.4% | 46.8% | 57.4% | 29.8% |
| TSLA | 47 | 53.2% | 61.7% | 53.2% | 53.2% |
| UNH | 47 | 55.3% | 53.2% | 55.3% | 46.8% |
| XOM | 47 | 61.7% | 55.3% | 61.7% | 55.3% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,082 | +26.2% | +5.6% | 0.37 | 50.6% |
| Top 3 by logistic, all sources (VADER) | 1,082 | +19.7% | +4.3% | 0.31 | 50.2% |
| Top 3 by logistic, all sources (FinBERT) | 1,082 | +20.7% | +4.5% | 0.32 | 50.2% |
| Top 3 by gradient boosting | 1,023 | +51.0% | +10.7% | 0.62 | 36.8% |
| Top 3 by ensemble | 1,023 | +5.7% | +1.4% | 0.17 | 45.8% |
| Buy every stock, every session | 1,082 | -15.3% | -3.8% | -0.13 | 51.9% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,082 | -27.2% | -7.1% | -0.44 | 46.8% |
| Top 3 by gradient boosting | 1,023 | -43.6% | -13.2% | -0.82 | 38.4% |
| Top 3 by ensemble | 1,023 | -17.2% | -4.5% | -0.22 | 46.1% |
| Every stock minus SPY | 1,082 | -57.3% | -18.0% | -2.57 | 41.9% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7786 |  |
| earnings | 10 | 0 | 500 |  |
| finbert | 10 | 0 | 883 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 995 |  |
| macro_yahoo | 1 | 0 | 1090 |  |
| major_news | 10 | 0 | 1000 |  |
| prices | 11 | 0 | 11957 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| yahoo_rss | 10 | 0 | 186 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-01 | 0 | 8 | 0 |
| MSFT | ok | 2026-12-01 | 0 | 8 | 0 |
| NVDA | ok | 2026-12-01 | 0 | 8 | 0 |
| AMZN | ok | 2026-12-01 | 0 | 8 | 0 |
| GOOGL | ok | 2026-12-01 | 0 | 8 | 0 |
| META | ok | 2026-12-01 | 0 | 8 | 0 |
| TSLA | ok | 2026-12-01 | 0 | 8 | 0 |
| JPM | ok | 2026-12-01 | 0 | 8 | 0 |
| XOM | ok | 2026-12-01 | 0 | 8 | 0 |
| UNH | ok | 2026-12-01 | 0 | 8 | 0 |

---

Educational project. Not financial advice.

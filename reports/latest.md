# Stock prediction lab: latest report

Generated 2026-12-08 07:41 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | XOM | **60.6%** | **Buy at open** | 42.8% | – | 5 | positive (+0.14) | negative (-0.41) |
| 2 | AAPL | **56.2%** | **Buy at open** | 52.4% | **Outperform** | 64 | positive (+0.06) | neutral (+0.03) |
| 3 | GOOGL | **55.7%** | **Buy at open** | 50.6% | – | 32 | positive (+0.09) | neutral (+0.00) |
| 4 | UNH | **51.8%** | Stay out | 46.4% | – | 4 | positive (+0.18) | neutral (+0.02) |
| 5 | TSLA | **49.9%** | Stay out | 61.0% | **Outperform** | 68 | negative (-0.12) | negative (-0.39) |
| 6 | META | **49.9%** | Stay out | 50.2% | – | 40 | neutral (-0.00) | neutral (+0.04) |
| 7 | AMZN | **48.0%** | Stay out | 56.8% | **Outperform** | 44 | positive (+0.15) | positive (+0.15) |
| 8 | NVDA | **40.5%** | Stay out | 36.0% | – | 83 | negative (-0.12) | negative (-0.32) |
| 9 | MSFT | **36.9%** | Stay out | 38.2% | – | 35 | negative (-0.10) | negative (-0.14) |
| 10 | JPM | **36.1%** | Stay out | 41.9% | – | 34 | positive (+0.06) | negative (-0.09) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 53.9% | 59.6% | 56.2% | 52.4% | 52.4% | 49.3% | 56.0% | 50.9% |
| AMZN | 53.0% | 52.6% | 48.0% | 56.8% | 53.0% | 50.8% | 52.8% | 53.8% |
| GOOGL | 51.1% | 55.8% | 55.7% | 50.6% | 55.5% | 50.1% | 55.7% | 50.4% |
| JPM | 47.7% | 36.9% | 36.1% | 41.9% | 55.3% | 49.5% | 46.1% | 45.7% |
| META | 50.7% | 52.1% | 49.9% | 50.2% | 53.2% | 46.8% | 52.7% | 48.5% |
| MSFT | 44.8% | 36.1% | 36.9% | 38.2% | 54.8% | 49.3% | 45.5% | 43.8% |
| NVDA | 40.0% | 39.6% | 40.5% | 36.0% | 56.9% | 48.4% | 48.3% | 42.2% |
| TSLA | 53.9% | 46.8% | 49.9% | 61.0% | 46.2% | 47.9% | 46.5% | 54.5% |
| UNH | 48.1% | 51.3% | 51.8% | 46.4% | 55.8% | 48.3% | 53.6% | 47.4% |
| XOM | 58.5% | 57.3% | 60.6% | 42.8% | 54.9% | 51.4% | 56.1% | 47.1% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 500 | **50.2%** | 45.8%–54.6% | 45.2% | 51.6% | no | 0.2521 |
| Live, logistic, all sources (VADER) | 500 | **53.8%** | 49.4%–58.2% | 45.2% | 51.6% | no | 0.2518 |
| Live, logistic, all sources (FinBERT) | 500 | **54.2%** | 49.8%–58.6% | 45.2% | 51.6% | no | 0.2514 |
| Live, gradient boosting | 500 | **50.8%** | 46.4%–55.2% | 45.2% | 51.6% | no | 0.2504 |
| Live, ensemble | 500 | **53.0%** | 48.6%–57.4% | 45.2% | 51.6% | no | 0.2481 |
| Historical replay, logistic, price only | 10,358 | **50.9%** | 50.0%–51.9% | 52.2% | 49.8% | no | 0.2523 |
| Historical replay, logistic, all sources (VADER) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, gradient boosting | 9,768 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,768 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 500 | **54.6%** | 50.2%–59.0% | 45.6% | 48.4% | within noise | 0.2532 |
| Live, gradient boosting | 500 | **52.8%** | 48.4%–57.2% | 45.6% | 48.4% | no | 0.2492 |
| Live, ensemble | 500 | **54.6%** | 50.2%–59.0% | 45.6% | 48.4% | within noise | 0.2491 |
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
| under 40% | 40.0% (n=25) | 42.7% (n=75) | 42.5% (n=80) | 44.4% (n=9) | 33.3% (n=18) |
| 40–45% | 44.4% (n=63) | 44.0% (n=84) | 40.0% (n=80) | 28.1% (n=57) | 32.9% (n=73) |
| 45–48% | 42.7% (n=75) | 38.6% (n=57) | 46.0% (n=63) | 53.9% (n=76) | 46.9% (n=81) |
| 48–50% | 48.2% (n=56) | 40.0% (n=45) | 38.0% (n=50) | 44.3% (n=70) | 47.8% (n=69) |
| 50–52% | 48.4% (n=64) | 51.2% (n=41) | 54.8% (n=31) | 47.2% (n=89) | 42.3% (n=78) |
| 52–55% | 41.6% (n=113) | 37.9% (n=66) | 46.0% (n=63) | 40.9% (n=93) | 53.3% (n=90) |
| 55–60% | 53.9% (n=76) | 53.9% (n=76) | 47.3% (n=74) | 48.6% (n=72) | 48.5% (n=68) |
| 60% or more | 35.7% (n=28) | 53.6% (n=56) | 52.5% (n=59) | 55.9% (n=34) | 47.8% (n=23) |
| **Average gap** | **6.2 pts** | **7.2 pts** | **7.0 pts** | **8.3 pts** | **5.0 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 41.9% (n=74) | – | 50.0% (n=14) |
| 40–45% | 40.2% (n=92) | 0.0% (n=1) | 39.4% (n=71) |
| 45–48% | 42.9% (n=56) | 34.9% (n=43) | 40.6% (n=106) |
| 48–50% | 41.9% (n=43) | 44.2% (n=190) | 43.9% (n=82) |
| 50–52% | 51.2% (n=43) | 48.6% (n=259) | 50.6% (n=79) |
| 52–55% | 54.8% (n=62) | 42.9% (n=7) | 50.0% (n=80) |
| 55–60% | 44.6% (n=65) | – | 51.6% (n=64) |
| 60% or more | 50.8% (n=65) | – | 25.0% (n=4) |
| **Average gap** | **6.2 pts** | **4.2 pts** | **4.7 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 416 | 47.4% | -0.3% | -1.3% | -0.046 |
| FinBERT | 332 | 49.4% | -0.2% | -0.3% | +0.015 |

The two scorers agree on the direction of the mood on 62% of 510 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 50 | 42.0% | 52.0% | 52.0% | 40.0% | 50.0% | 56.0% |
| AMZN | 50 | 52.0% | 56.0% | 56.0% | 40.0% | 46.0% | 46.0% |
| GOOGL | 50 | 60.0% | 60.0% | 58.0% | 56.0% | 72.0% | 38.0% |
| JPM | 50 | 46.0% | 50.0% | 58.0% | 36.0% | 40.0% | 36.0% |
| META | 50 | 46.0% | 58.0% | 56.0% | 58.0% | 56.0% | 44.0% |
| MSFT | 50 | 42.0% | 50.0% | 50.0% | 60.0% | 44.0% | 44.0% |
| NVDA | 50 | 54.0% | 56.0% | 56.0% | 56.0% | 60.0% | 30.0% |
| TSLA | 50 | 52.0% | 56.0% | 56.0% | 50.0% | 54.0% | 52.0% |
| UNH | 50 | 52.0% | 46.0% | 44.0% | 58.0% | 52.0% | 50.0% |
| XOM | 50 | 56.0% | 54.0% | 56.0% | 54.0% | 56.0% | 56.0% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 50 | 60.0% | 46.0% | 64.0% | 62.0% |
| AMZN | 50 | 52.0% | 52.0% | 52.0% | 50.0% |
| GOOGL | 50 | 56.0% | 56.0% | 54.0% | 40.0% |
| JPM | 50 | 44.0% | 56.0% | 44.0% | 40.0% |
| META | 50 | 52.0% | 44.0% | 48.0% | 38.0% |
| MSFT | 50 | 54.0% | 50.0% | 54.0% | 44.0% |
| NVDA | 50 | 56.0% | 48.0% | 56.0% | 32.0% |
| TSLA | 50 | 52.0% | 64.0% | 54.0% | 52.0% |
| UNH | 50 | 58.0% | 56.0% | 58.0% | 44.0% |
| XOM | 50 | 62.0% | 56.0% | 62.0% | 54.0% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,086 | +22.6% | +4.8% | 0.33 | 50.4% |
| Top 3 by logistic, all sources (VADER) | 1,086 | +18.0% | +3.9% | 0.29 | 50.1% |
| Top 3 by logistic, all sources (FinBERT) | 1,086 | +18.6% | +4.0% | 0.30 | 50.0% |
| Top 3 by gradient boosting | 1,027 | +48.9% | +10.3% | 0.60 | 36.6% |
| Top 3 by ensemble | 1,027 | +4.3% | +1.0% | 0.15 | 45.8% |
| Buy every stock, every session | 1,086 | -16.5% | -4.1% | -0.15 | 51.8% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,086 | -28.4% | -7.5% | -0.47 | 46.8% |
| Top 3 by gradient boosting | 1,027 | -43.6% | -13.1% | -0.82 | 38.3% |
| Top 3 by ensemble | 1,027 | -17.1% | -4.5% | -0.21 | 46.2% |
| Every stock minus SPY | 1,086 | -57.8% | -18.1% | -2.60 | 41.8% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7786 |  |
| earnings | 10 | 0 | 500 |  |
| finbert | 10 | 0 | 1007 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 1000 |  |
| macro_yahoo | 1 | 0 | 1089 |  |
| major_news | 10 | 0 | 1000 |  |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11946 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 184 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-07 | 0 | 8 | 64 |
| MSFT | ok | 2026-12-07 | 0 | 8 | 35 |
| NVDA | ok | 2026-12-07 | 0 | 8 | 83 |
| AMZN | ok | 2026-12-07 | 0 | 8 | 44 |
| GOOGL | ok | 2026-12-07 | 0 | 8 | 32 |
| META | ok | 2026-12-07 | 0 | 8 | 40 |
| TSLA | ok | 2026-12-07 | 0 | 8 | 68 |
| JPM | ok | 2026-12-07 | 0 | 8 | 34 |
| XOM | ok | 2026-12-07 | 0 | 8 | 5 |
| UNH | ok | 2026-12-07 | 0 | 8 | 4 |

---

Educational project. Not financial advice.

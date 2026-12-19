# Stock prediction lab: latest report

Generated 2026-12-19 01:17 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | AAPL | **59.0%** | **Buy at open** | 47.0% | – | 44 | positive (+0.16) | positive (+0.05) |
| 2 | NVDA | **53.7%** | **Buy at open** | 41.7% | – | 64 | neutral (-0.02) | negative (-0.08) |
| 3 | JPM | **49.0%** | Stay out | 41.0% | – | 32 | negative (-0.07) | neutral (-0.02) |
| 4 | XOM | **47.6%** | Stay out | 35.2% | – | 13 | positive (+0.19) | positive (+0.29) |
| 5 | AMZN | **46.9%** | Stay out | 48.1% | – | 45 | positive (+0.16) | positive (+0.14) |
| 6 | UNH | **46.4%** | Stay out | 40.0% | – | 13 | neutral (-0.01) | positive (+0.11) |
| 7 | TSLA | **45.2%** | Stay out | 48.0% | – | 31 | neutral (+0.01) | positive (+0.20) |
| 8 | META | **41.5%** | Stay out | 38.1% | – | 27 | positive (+0.09) | neutral (+0.03) |
| 9 | MSFT | **40.2%** | Stay out | 37.0% | – | 40 | positive (+0.16) | positive (+0.23) |
| 10 | GOOGL | **37.3%** | Stay out | 29.1% | – | 32 | positive (+0.05) | positive (+0.08) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 61.1% | 58.9% | 59.0% | 47.0% | 57.6% | 50.2% | 58.2% | 48.6% |
| AMZN | 47.6% | 49.1% | 46.9% | 48.1% | 54.1% | 49.7% | 51.6% | 48.9% |
| GOOGL | 38.7% | 34.8% | 37.3% | 29.1% | 44.9% | 48.9% | 39.8% | 39.0% |
| JPM | 49.8% | 47.8% | 49.0% | 41.0% | 58.3% | 49.6% | 53.1% | 45.3% |
| META | 46.4% | 41.0% | 41.5% | 38.1% | 61.3% | 53.7% | 51.2% | 45.9% |
| MSFT | 49.1% | 41.0% | 40.2% | 37.0% | 56.6% | 50.2% | 48.8% | 43.6% |
| NVDA | 56.0% | 53.3% | 53.7% | 41.7% | 44.5% | 49.4% | 48.9% | 45.5% |
| TSLA | 52.8% | 44.9% | 45.2% | 48.0% | 53.1% | 48.9% | 49.0% | 48.5% |
| UNH | 50.7% | 45.7% | 46.4% | 40.0% | 56.7% | 51.8% | 51.2% | 45.9% |
| XOM | 48.3% | 47.7% | 47.6% | 35.2% | 56.9% | 50.2% | 52.3% | 42.7% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 580 | **50.7%** | 46.6%–54.8% | 45.5% | 52.2% | no | 0.2528 |
| Live, logistic, all sources (VADER) | 580 | **52.1%** | 48.0%–56.1% | 45.5% | 52.2% | no | 0.2547 |
| Live, logistic, all sources (FinBERT) | 580 | **52.9%** | 48.9%–57.0% | 45.5% | 52.2% | no | 0.2539 |
| Live, gradient boosting | 580 | **49.0%** | 44.9%–53.0% | 45.5% | 52.2% | no | 0.2550 |
| Live, ensemble | 580 | **50.9%** | 46.8%–54.9% | 45.5% | 52.2% | no | 0.2518 |
| Historical replay, logistic, price only | 10,368 | **50.9%** | 50.0%–51.9% | 52.2% | 49.7% | no | 0.2524 |
| Historical replay, logistic, all sources (VADER) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, gradient boosting | 9,778 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,778 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 580 | **54.8%** | 50.8%–58.9% | 45.3% | 48.3% | within noise | 0.2517 |
| Live, gradient boosting | 580 | **51.9%** | 47.8%–56.0% | 45.3% | 48.3% | no | 0.2491 |
| Live, ensemble | 580 | **54.7%** | 50.6%–58.7% | 45.3% | 48.3% | within noise | 0.2482 |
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
| under 40% | 47.1% (n=34) | 45.1% (n=91) | 45.7% (n=92) | 44.4% (n=9) | 40.9% (n=22) |
| 40–45% | 48.6% (n=74) | 44.0% (n=91) | 40.0% (n=90) | 36.4% (n=66) | 36.2% (n=80) |
| 45–48% | 40.4% (n=89) | 41.9% (n=62) | 45.6% (n=68) | 55.4% (n=83) | 48.9% (n=94) |
| 48–50% | 42.9% (n=63) | 42.0% (n=50) | 40.7% (n=59) | 44.0% (n=84) | 48.1% (n=77) |
| 50–52% | 49.3% (n=73) | 46.9% (n=49) | 52.8% (n=36) | 47.4% (n=97) | 42.9% (n=84) |
| 52–55% | 43.0% (n=128) | 38.5% (n=78) | 45.9% (n=74) | 45.5% (n=112) | 52.3% (n=107) |
| 55–60% | 51.7% (n=87) | 52.7% (n=91) | 45.6% (n=90) | 43.5% (n=85) | 45.5% (n=88) |
| 60% or more | 40.6% (n=32) | 51.5% (n=68) | 52.1% (n=71) | 43.2% (n=44) | 39.3% (n=28) |
| **Average gap** | **7.7 pts** | **7.7 pts** | **7.6 pts** | **8.4 pts** | **5.9 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 41.4% (n=87) | – | 47.1% (n=17) |
| 40–45% | 39.3% (n=107) | 0.0% (n=1) | 38.8% (n=80) |
| 45–48% | 42.9% (n=63) | 34.0% (n=47) | 40.5% (n=126) |
| 48–50% | 42.0% (n=50) | 45.2% (n=230) | 44.2% (n=95) |
| 50–52% | 50.0% (n=52) | 47.3% (n=292) | 48.3% (n=89) |
| 52–55% | 53.5% (n=71) | 50.0% (n=10) | 48.9% (n=94) |
| 55–60% | 42.5% (n=73) | – | 54.7% (n=75) |
| 60% or more | 54.5% (n=77) | – | 25.0% (n=4) |
| **Average gap** | **5.9 pts** | **4.5 pts** | **4.8 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 480 | 47.3% | -0.3% | -1.0% | -0.054 |
| FinBERT | 385 | 49.9% | -0.2% | -0.2% | +0.007 |

The two scorers agree on the direction of the mood on 61% of 590 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 58 | 41.4% | 50.0% | 50.0% | 43.1% | 48.3% | 53.4% |
| AMZN | 58 | 53.4% | 53.4% | 58.6% | 39.7% | 48.3% | 48.3% |
| GOOGL | 58 | 58.6% | 58.6% | 56.9% | 51.7% | 67.2% | 37.9% |
| JPM | 58 | 46.6% | 48.3% | 55.2% | 36.2% | 37.9% | 37.9% |
| META | 58 | 50.0% | 56.9% | 55.2% | 56.9% | 55.2% | 44.8% |
| MSFT | 58 | 41.4% | 48.3% | 48.3% | 56.9% | 43.1% | 44.8% |
| NVDA | 58 | 55.2% | 56.9% | 56.9% | 53.4% | 55.2% | 32.8% |
| TSLA | 58 | 53.4% | 55.2% | 55.2% | 44.8% | 53.4% | 53.4% |
| UNH | 58 | 51.7% | 41.4% | 39.7% | 53.4% | 44.8% | 46.6% |
| XOM | 58 | 55.2% | 51.7% | 53.4% | 53.4% | 55.2% | 55.2% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 58 | 56.9% | 44.8% | 60.3% | 60.3% |
| AMZN | 58 | 55.2% | 55.2% | 55.2% | 50.0% |
| GOOGL | 58 | 55.2% | 55.2% | 53.4% | 39.7% |
| JPM | 58 | 46.6% | 51.7% | 44.8% | 39.7% |
| META | 58 | 55.2% | 46.6% | 51.7% | 36.2% |
| MSFT | 58 | 53.4% | 46.6% | 53.4% | 43.1% |
| NVDA | 58 | 51.7% | 46.6% | 51.7% | 34.5% |
| TSLA | 58 | 53.4% | 62.1% | 55.2% | 53.4% |
| UNH | 58 | 58.6% | 56.9% | 58.6% | 43.1% |
| XOM | 58 | 62.1% | 53.4% | 62.1% | 53.4% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,095 | +21.6% | +4.6% | 0.32 | 50.2% |
| Top 3 by logistic, all sources (VADER) | 1,095 | +15.5% | +3.4% | 0.27 | 50.0% |
| Top 3 by logistic, all sources (FinBERT) | 1,095 | +17.5% | +3.8% | 0.29 | 49.9% |
| Top 3 by gradient boosting | 1,036 | +43.8% | +9.2% | 0.55 | 36.6% |
| Top 3 by ensemble | 1,036 | +1.0% | +0.2% | 0.11 | 45.6% |
| Buy every stock, every session | 1,095 | -18.0% | -4.5% | -0.17 | 51.9% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,095 | -29.4% | -7.7% | -0.48 | 46.8% |
| Top 3 by gradient boosting | 1,036 | -42.8% | -12.7% | -0.79 | 38.1% |
| Top 3 by ensemble | 1,036 | -17.8% | -4.7% | -0.22 | 46.2% |
| Every stock minus SPY | 1,095 | -58.6% | -18.4% | -2.64 | 41.7% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7762 |  |
| earnings | 10 | 0 | 400 |  |
| finbert | 10 | 0 | 683 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 1004 |  |
| macro_yahoo | 1 | 0 | 1090 |  |
| major_news | 10 | 0 | 1000 |  |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11957 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 175 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-18 | 0 | 8 | 44 |
| MSFT | ok | 2026-12-18 | 0 | 8 | 40 |
| NVDA | ok | 2026-12-18 | 0 | 8 | 64 |
| AMZN | ok | 2026-12-18 | 0 | 8 | 45 |
| GOOGL | ok | 2026-12-18 | 0 | 8 | 32 |
| META | ok | 2026-12-18 | 0 | 8 | 27 |
| TSLA | ok | 2026-12-18 | 0 | 8 | 31 |
| JPM | ok | 2026-12-18 | 0 | 8 | 32 |
| XOM | ok | 2026-12-18 | 0 | 8 | 13 |
| UNH | ok | 2026-12-18 | 0 | 8 | 13 |

---

Educational project. Not financial advice.

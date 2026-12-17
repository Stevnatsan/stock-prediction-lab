# Stock prediction lab: latest report

Generated 2026-12-17 02:23 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | AAPL | **53.6%** | **Buy at open** | 59.7% | **Outperform** | 82 | positive (+0.06) | positive (+0.08) |
| 2 | TSLA | **53.4%** | **Buy at open** | 53.5% | **Outperform** | 44 | positive (+0.13) | neutral (+0.03) |
| 3 | AMZN | **51.2%** | Stay out | 47.9% | – | 56 | positive (+0.21) | positive (+0.06) |
| 4 | UNH | **47.1%** | Stay out | 48.4% | – | 35 | positive (+0.12) | neutral (+0.02) |
| 5 | NVDA | **46.9%** | Stay out | 49.0% | – | 103 | neutral (-0.03) | negative (-0.14) |
| 6 | JPM | **46.2%** | Stay out | 57.3% | **Outperform** | 34 | neutral (+0.02) | neutral (-0.04) |
| 7 | META | **45.7%** | Stay out | 34.4% | – | 54 | positive (+0.14) | positive (+0.15) |
| 8 | XOM | **42.8%** | Stay out | 48.7% | – | 12 | neutral (+0.04) | negative (-0.15) |
| 9 | MSFT | **39.1%** | Stay out | 35.5% | – | 52 | neutral (+0.05) | negative (-0.12) |
| 10 | GOOGL | **38.4%** | Stay out | 51.3% | – | 51 | positive (+0.06) | positive (+0.08) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 57.1% | 60.9% | 59.0% | 59.7% | 46.3% | 50.1% | 53.6% | 54.9% |
| AMZN | 51.1% | 55.1% | 55.1% | 47.9% | 47.3% | 50.1% | 51.2% | 49.0% |
| GOOGL | 37.9% | 36.6% | 39.7% | 51.3% | 40.2% | 53.0% | 38.4% | 52.1% |
| JPM | 43.7% | 51.1% | 52.4% | 57.3% | 41.3% | 50.1% | 46.2% | 53.7% |
| META | 47.4% | 42.6% | 43.2% | 34.4% | 48.8% | 52.1% | 45.7% | 43.3% |
| MSFT | 35.1% | 36.4% | 35.9% | 35.5% | 41.8% | 50.1% | 39.1% | 42.8% |
| NVDA | 44.6% | 52.1% | 52.8% | 49.0% | 41.7% | 49.4% | 46.9% | 49.2% |
| TSLA | 53.6% | 58.8% | 58.4% | 53.5% | 47.9% | 48.5% | 53.4% | 51.0% |
| UNH | 56.0% | 52.3% | 53.0% | 48.4% | 41.8% | 50.1% | 47.1% | 49.2% |
| XOM | 42.4% | 43.2% | 43.0% | 48.7% | 42.3% | 50.1% | 42.8% | 49.4% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 560 | **50.9%** | 46.8%–55.0% | 43.8% | 51.4% | no | 0.2521 |
| Live, logistic, all sources (VADER) | 560 | **52.1%** | 48.0%–56.3% | 43.8% | 51.4% | no | 0.2540 |
| Live, logistic, all sources (FinBERT) | 560 | **52.9%** | 48.7%–57.0% | 43.8% | 51.4% | no | 0.2534 |
| Live, gradient boosting | 560 | **50.0%** | 45.9%–54.1% | 43.8% | 51.4% | no | 0.2539 |
| Live, ensemble | 560 | **51.2%** | 47.1%–55.4% | 43.8% | 51.4% | no | 0.2510 |
| Historical replay, logistic, price only | 10,368 | **50.9%** | 50.0%–51.9% | 52.2% | 49.7% | no | 0.2524 |
| Historical replay, logistic, all sources (VADER) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, gradient boosting | 9,778 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,778 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 560 | **54.8%** | 50.7%–58.9% | 45.7% | 47.7% | within noise | 0.2518 |
| Live, gradient boosting | 560 | **52.7%** | 48.5%–56.8% | 45.7% | 47.7% | no | 0.2490 |
| Live, ensemble | 560 | **54.6%** | 50.5%–58.8% | 45.7% | 47.7% | within noise | 0.2483 |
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
| under 40% | 40.0% (n=30) | 41.9% (n=86) | 42.5% (n=87) | 44.4% (n=9) | 31.6% (n=19) |
| 40–45% | 45.7% (n=70) | 42.7% (n=89) | 38.6% (n=88) | 27.6% (n=58) | 33.8% (n=77) |
| 45–48% | 39.1% (n=87) | 41.0% (n=61) | 45.6% (n=68) | 53.8% (n=80) | 46.7% (n=90) |
| 48–50% | 42.9% (n=63) | 40.8% (n=49) | 39.7% (n=58) | 41.2% (n=80) | 47.4% (n=76) |
| 50–52% | 47.1% (n=70) | 44.7% (n=47) | 50.0% (n=34) | 46.9% (n=96) | 41.5% (n=82) |
| 52–55% | 42.5% (n=127) | 36.8% (n=76) | 43.7% (n=71) | 45.0% (n=109) | 51.0% (n=104) |
| 55–60% | 51.2% (n=84) | 52.3% (n=88) | 44.2% (n=86) | 42.9% (n=84) | 44.0% (n=84) |
| 60% or more | 34.5% (n=29) | 48.4% (n=64) | 50.0% (n=68) | 43.2% (n=44) | 39.3% (n=28) |
| **Average gap** | **7.8 pts** | **8.0 pts** | **8.2 pts** | **9.9 pts** | **6.7 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 42.2% (n=83) | – | 46.7% (n=15) |
| 40–45% | 39.8% (n=103) | 0.0% (n=1) | 39.7% (n=78) |
| 45–48% | 43.3% (n=60) | 34.0% (n=47) | 40.5% (n=121) |
| 48–50% | 40.4% (n=47) | 44.8% (n=221) | 44.4% (n=90) |
| 50–52% | 49.0% (n=51) | 48.4% (n=283) | 48.9% (n=88) |
| 52–55% | 55.1% (n=69) | 50.0% (n=8) | 49.4% (n=89) |
| 55–60% | 42.9% (n=70) | – | 54.7% (n=75) |
| 60% or more | 54.5% (n=77) | – | 25.0% (n=4) |
| **Average gap** | **6.2 pts** | **4.1 pts** | **4.4 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 464 | 45.7% | -0.3% | -1.0% | -0.062 |
| FinBERT | 372 | 49.2% | -0.3% | -0.3% | +0.012 |

The two scorers agree on the direction of the mood on 60% of 570 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 56 | 39.3% | 48.2% | 48.2% | 42.9% | 46.4% | 51.8% |
| AMZN | 56 | 51.8% | 53.6% | 57.1% | 39.3% | 46.4% | 46.4% |
| GOOGL | 56 | 60.7% | 60.7% | 58.9% | 53.6% | 69.6% | 35.7% |
| JPM | 56 | 48.2% | 48.2% | 55.4% | 35.7% | 37.5% | 35.7% |
| META | 56 | 51.8% | 58.9% | 57.1% | 58.9% | 57.1% | 42.9% |
| MSFT | 56 | 42.9% | 50.0% | 50.0% | 58.9% | 44.6% | 42.9% |
| NVDA | 56 | 55.4% | 55.4% | 55.4% | 55.4% | 57.1% | 30.4% |
| TSLA | 56 | 51.8% | 53.6% | 53.6% | 46.4% | 51.8% | 51.8% |
| UNH | 56 | 51.8% | 41.1% | 39.3% | 55.4% | 46.4% | 46.4% |
| XOM | 56 | 55.4% | 51.8% | 53.6% | 53.6% | 55.4% | 53.6% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 56 | 58.9% | 46.4% | 62.5% | 60.7% |
| AMZN | 56 | 53.6% | 55.4% | 53.6% | 51.8% |
| GOOGL | 56 | 53.6% | 53.6% | 51.8% | 39.3% |
| JPM | 56 | 46.4% | 53.6% | 44.6% | 41.1% |
| META | 56 | 53.6% | 46.4% | 50.0% | 37.5% |
| MSFT | 56 | 53.6% | 48.2% | 53.6% | 42.9% |
| NVDA | 56 | 53.6% | 48.2% | 53.6% | 32.1% |
| TSLA | 56 | 53.6% | 62.5% | 55.4% | 53.6% |
| UNH | 56 | 60.7% | 57.1% | 60.7% | 42.9% |
| XOM | 56 | 60.7% | 55.4% | 60.7% | 55.4% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,093 | +16.5% | +3.6% | 0.27 | 50.1% |
| Top 3 by logistic, all sources (VADER) | 1,093 | +11.2% | +2.5% | 0.22 | 49.9% |
| Top 3 by logistic, all sources (FinBERT) | 1,093 | +13.2% | +2.9% | 0.24 | 49.8% |
| Top 3 by gradient boosting | 1,034 | +42.2% | +9.0% | 0.54 | 36.5% |
| Top 3 by ensemble | 1,034 | -2.4% | -0.6% | 0.06 | 45.5% |
| Buy every stock, every session | 1,093 | -20.9% | -5.2% | -0.21 | 51.8% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,093 | -29.2% | -7.7% | -0.48 | 46.8% |
| Top 3 by gradient boosting | 1,034 | -42.6% | -12.7% | -0.79 | 38.1% |
| Top 3 by ensemble | 1,034 | -18.3% | -4.8% | -0.23 | 46.2% |
| Every stock minus SPY | 1,093 | -58.6% | -18.4% | -2.65 | 41.6% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7762 |  |
| earnings | 10 | 0 | 500 |  |
| finbert | 10 | 0 | 751 |  |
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
| yahoo_rss | 10 | 0 | 173 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-16 | 0 | 8 | 82 |
| MSFT | ok | 2026-12-16 | 0 | 8 | 52 |
| NVDA | ok | 2026-12-16 | 0 | 8 | 103 |
| AMZN | ok | 2026-12-16 | 0 | 8 | 56 |
| GOOGL | ok | 2026-12-16 | 0 | 8 | 51 |
| META | ok | 2026-12-16 | 0 | 8 | 54 |
| TSLA | ok | 2026-12-16 | 0 | 8 | 44 |
| JPM | ok | 2026-12-16 | 0 | 8 | 34 |
| XOM | ok | 2026-12-16 | 0 | 8 | 12 |
| UNH | ok | 2026-12-16 | 0 | 8 | 35 |

---

Educational project. Not financial advice.

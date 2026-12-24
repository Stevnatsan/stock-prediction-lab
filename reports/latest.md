# Stock prediction lab: latest report

Generated 2026-12-24 02:37 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | JPM | **52.3%** | **Buy at open** | 48.1% | – | 23 | positive (+0.10) | neutral (-0.05) |
| 2 | AMZN | **51.6%** | Stay out | 58.5% | **Outperform** | 55 | positive (+0.28) | positive (+0.05) |
| 3 | NVDA | **51.4%** | Stay out | 49.9% | – | 80 | neutral (+0.02) | positive (+0.07) |
| 4 | UNH | **51.2%** | Stay out | 30.6% | – | 9 | positive (+0.12) | negative (-0.11) |
| 5 | MSFT | **50.2%** | Stay out | 37.9% | – | 39 | positive (+0.07) | negative (-0.08) |
| 6 | XOM | **49.9%** | Stay out | 64.0% | **Outperform** | 13 | neutral (+0.03) | positive (+0.12) |
| 7 | AAPL | **49.8%** | Stay out | 46.2% | – | 34 | positive (+0.11) | neutral (+0.04) |
| 8 | GOOGL | **49.8%** | Stay out | 47.7% | – | 30 | positive (+0.18) | positive (+0.17) |
| 9 | META | **47.1%** | Stay out | 42.9% | – | 36 | positive (+0.17) | neutral (-0.03) |
| 10 | TSLA | **45.9%** | Stay out | 46.2% | – | 37 | positive (+0.05) | positive (+0.21) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 50.6% | 45.2% | 44.3% | 46.2% | 54.4% | 49.4% | 49.8% | 47.8% |
| AMZN | 52.9% | 50.5% | 53.7% | 58.5% | 52.8% | 47.8% | 51.6% | 53.2% |
| GOOGL | 57.8% | 51.3% | 53.5% | 47.7% | 48.2% | 44.9% | 49.8% | 46.3% |
| JPM | 56.0% | 54.8% | 53.8% | 48.1% | 49.7% | 46.1% | 52.3% | 47.1% |
| META | 46.3% | 37.4% | 38.2% | 42.9% | 56.7% | 48.7% | 47.1% | 45.8% |
| MSFT | 58.7% | 49.7% | 49.8% | 37.9% | 50.7% | 48.1% | 50.2% | 43.0% |
| NVDA | 59.3% | 55.2% | 55.8% | 49.9% | 47.5% | 45.5% | 51.4% | 47.7% |
| TSLA | 50.0% | 44.8% | 45.6% | 46.2% | 47.0% | 44.3% | 45.9% | 45.3% |
| UNH | 50.0% | 45.7% | 45.3% | 30.6% | 56.6% | 50.5% | 51.2% | 40.6% |
| XOM | 53.8% | 49.8% | 49.4% | 64.0% | 49.9% | 48.1% | 49.9% | 56.0% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 610 | **50.7%** | 46.7%–54.6% | 46.2% | 51.6% | no | 0.2526 |
| Live, logistic, all sources (VADER) | 610 | **51.5%** | 47.5%–55.4% | 46.2% | 51.6% | no | 0.2546 |
| Live, logistic, all sources (FinBERT) | 610 | **52.5%** | 48.5%–56.4% | 46.2% | 51.6% | no | 0.2537 |
| Live, gradient boosting | 610 | **49.7%** | 45.7%–53.6% | 46.2% | 51.6% | no | 0.2543 |
| Live, ensemble | 610 | **51.3%** | 47.3%–55.3% | 46.2% | 51.6% | no | 0.2515 |
| Historical replay, logistic, price only | 10,368 | **50.9%** | 50.0%–51.9% | 52.2% | 49.7% | no | 0.2524 |
| Historical replay, logistic, all sources (VADER) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, gradient boosting | 9,778 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,778 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 610 | **54.8%** | 50.8%–58.7% | 45.4% | 47.9% | within noise | 0.2519 |
| Live, gradient boosting | 610 | **51.5%** | 47.5%–55.4% | 45.4% | 47.9% | no | 0.2492 |
| Live, ensemble | 610 | **54.6%** | 50.6%–58.5% | 45.4% | 47.9% | no | 0.2484 |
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
| under 40% | 45.7% (n=35) | 45.3% (n=95) | 46.3% (n=95) | 44.4% (n=9) | 39.1% (n=23) |
| 40–45% | 50.6% (n=77) | 42.6% (n=94) | 38.9% (n=95) | 36.2% (n=69) | 37.8% (n=82) |
| 45–48% | 41.5% (n=94) | 47.1% (n=70) | 50.0% (n=78) | 54.1% (n=85) | 49.0% (n=96) |
| 48–50% | 43.3% (n=67) | 45.5% (n=55) | 41.7% (n=60) | 45.5% (n=88) | 47.7% (n=86) |
| 50–52% | 50.6% (n=77) | 46.0% (n=50) | 52.6% (n=38) | 48.5% (n=103) | 43.8% (n=89) |
| 52–55% | 42.9% (n=133) | 39.0% (n=82) | 44.7% (n=76) | 46.2% (n=117) | 53.4% (n=116) |
| 55–60% | 51.1% (n=92) | 52.6% (n=95) | 46.9% (n=96) | 46.8% (n=94) | 46.7% (n=90) |
| 60% or more | 45.7% (n=35) | 52.2% (n=69) | 52.8% (n=72) | 42.2% (n=45) | 39.3% (n=28) |
| **Average gap** | **7.3 pts** | **6.7 pts** | **7.8 pts** | **7.3 pts** | **5.0 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 42.7% (n=96) | – | 44.4% (n=18) |
| 40–45% | 38.1% (n=113) | 0.0% (n=1) | 40.7% (n=86) |
| 45–48% | 43.9% (n=66) | 34.0% (n=47) | 40.0% (n=135) |
| 48–50% | 42.6% (n=54) | 45.8% (n=251) | 44.6% (n=101) |
| 50–52% | 49.1% (n=55) | 47.0% (n=300) | 48.4% (n=93) |
| 52–55% | 54.2% (n=72) | 45.5% (n=11) | 49.0% (n=96) |
| 55–60% | 42.7% (n=75) | – | 54.5% (n=77) |
| 60% or more | 54.4% (n=79) | – | 25.0% (n=4) |
| **Average gap** | **6.3 pts** | **4.4 pts** | **4.4 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 505 | 47.7% | -0.2% | -0.9% | -0.041 |
| FinBERT | 408 | 50.5% | -0.2% | -0.2% | +0.004 |

The two scorers agree on the direction of the mood on 62% of 620 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 61 | 41.0% | 50.8% | 50.8% | 44.3% | 49.2% | 52.5% |
| AMZN | 61 | 52.5% | 50.8% | 55.7% | 41.0% | 47.5% | 50.8% |
| GOOGL | 61 | 59.0% | 59.0% | 57.4% | 52.5% | 67.2% | 37.7% |
| JPM | 61 | 47.5% | 45.9% | 54.1% | 37.7% | 39.3% | 41.0% |
| META | 61 | 50.8% | 57.4% | 55.7% | 55.7% | 54.1% | 44.3% |
| MSFT | 61 | 42.6% | 50.8% | 50.8% | 57.4% | 45.9% | 44.3% |
| NVDA | 61 | 54.1% | 55.7% | 55.7% | 54.1% | 55.7% | 34.4% |
| TSLA | 61 | 52.5% | 54.1% | 54.1% | 44.3% | 52.5% | 54.1% |
| UNH | 61 | 52.5% | 39.3% | 37.7% | 54.1% | 45.9% | 47.5% |
| XOM | 61 | 54.1% | 50.8% | 52.5% | 55.7% | 55.7% | 55.7% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 61 | 54.1% | 45.9% | 57.4% | 59.0% |
| AMZN | 61 | 54.1% | 54.1% | 54.1% | 50.8% |
| GOOGL | 61 | 55.7% | 55.7% | 54.1% | 39.3% |
| JPM | 61 | 44.3% | 49.2% | 42.6% | 41.0% |
| META | 61 | 55.7% | 45.9% | 52.5% | 36.1% |
| MSFT | 61 | 55.7% | 45.9% | 55.7% | 41.0% |
| NVDA | 61 | 52.5% | 45.9% | 52.5% | 36.1% |
| TSLA | 61 | 54.1% | 62.3% | 55.7% | 52.5% |
| UNH | 61 | 59.0% | 57.4% | 59.0% | 42.6% |
| XOM | 61 | 62.3% | 52.5% | 62.3% | 55.7% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,098 | +20.6% | +4.4% | 0.31 | 50.2% |
| Top 3 by logistic, all sources (VADER) | 1,098 | +15.3% | +3.3% | 0.27 | 49.9% |
| Top 3 by logistic, all sources (FinBERT) | 1,098 | +18.0% | +3.9% | 0.29 | 49.9% |
| Top 3 by gradient boosting | 1,039 | +43.4% | +9.1% | 0.55 | 36.6% |
| Top 3 by ensemble | 1,039 | +1.9% | +0.5% | 0.12 | 45.6% |
| Buy every stock, every session | 1,098 | -17.8% | -4.4% | -0.16 | 51.8% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,098 | -30.0% | -7.8% | -0.50 | 46.7% |
| Top 3 by gradient boosting | 1,039 | -43.1% | -12.8% | -0.80 | 38.0% |
| Top 3 by ensemble | 1,039 | -18.9% | -4.9% | -0.24 | 46.1% |
| Every stock minus SPY | 1,098 | -58.9% | -18.4% | -2.66 | 41.6% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7762 |  |
| earnings | 10 | 0 | 400 |  |
| finbert | 10 | 0 | 649 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 1006 |  |
| macro_yahoo | 1 | 0 | 1090 |  |
| major_news | 10 | 0 | 999 |  |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11957 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 192 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-23 | 0 | 16 | 34 |
| MSFT | ok | 2026-12-23 | 0 | 16 | 39 |
| NVDA | ok | 2026-12-23 | 0 | 16 | 80 |
| AMZN | ok | 2026-12-23 | 0 | 16 | 55 |
| GOOGL | ok | 2026-12-23 | 0 | 16 | 30 |
| META | ok | 2026-12-23 | 0 | 16 | 36 |
| TSLA | ok | 2026-12-23 | 0 | 16 | 37 |
| JPM | ok | 2026-12-23 | 0 | 16 | 23 |
| XOM | ok | 2026-12-23 | 0 | 16 | 13 |
| UNH | ok | 2026-12-23 | 0 | 16 | 9 |

---

Educational project. Not financial advice.

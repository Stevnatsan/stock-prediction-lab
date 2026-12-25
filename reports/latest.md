# Stock prediction lab: latest report

Generated 2026-12-25 02:34 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | NVDA | **58.4%** | **Buy at open** | 64.1% | **Outperform** | 71 | neutral (-0.01) | positive (+0.09) |
| 2 | XOM | **57.4%** | **Buy at open** | 60.9% | **Outperform** | 11 | neutral (-0.00) | positive (+0.36) |
| 3 | GOOGL | **56.0%** | **Buy at open** | 49.7% | – | 37 | positive (+0.13) | positive (+0.15) |
| 4 | JPM | **55.3%** | Stay out | 44.2% | – | 14 | neutral (+0.03) | negative (-0.06) |
| 5 | MSFT | **51.9%** | Stay out | 42.2% | – | 33 | positive (+0.18) | positive (+0.07) |
| 6 | UNH | **51.6%** | Stay out | 35.5% | – | 7 | positive (+0.43) | positive (+0.27) |
| 7 | AMZN | **49.3%** | Stay out | 51.7% | – | 48 | positive (+0.19) | positive (+0.09) |
| 8 | META | **48.3%** | Stay out | 48.5% | – | 42 | positive (+0.13) | positive (+0.10) |
| 9 | TSLA | **47.4%** | Stay out | 46.1% | – | 32 | positive (+0.06) | positive (+0.29) |
| 10 | AAPL | **46.4%** | Stay out | 47.4% | – | 29 | positive (+0.20) | positive (+0.27) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 52.1% | 43.8% | 41.9% | 47.4% | 49.1% | 48.8% | 46.4% | 48.1% |
| AMZN | 49.8% | 49.7% | 51.7% | 51.7% | 48.8% | 48.8% | 49.3% | 50.3% |
| GOOGL | 65.1% | 63.5% | 65.6% | 49.7% | 48.6% | 48.8% | 56.0% | 49.3% |
| JPM | 56.1% | 58.1% | 56.3% | 44.2% | 52.5% | 49.3% | 55.3% | 46.8% |
| META | 49.5% | 47.0% | 47.4% | 48.5% | 49.7% | 48.8% | 48.3% | 48.7% |
| MSFT | 60.1% | 55.1% | 55.4% | 42.2% | 48.8% | 50.2% | 51.9% | 46.2% |
| NVDA | 64.1% | 65.1% | 66.2% | 64.1% | 51.7% | 49.1% | 58.4% | 56.6% |
| TSLA | 49.4% | 45.5% | 46.0% | 46.1% | 49.2% | 49.5% | 47.4% | 47.8% |
| UNH | 53.8% | 52.0% | 52.0% | 35.5% | 51.1% | 49.8% | 51.6% | 42.6% |
| XOM | 62.7% | 64.2% | 63.1% | 60.9% | 50.5% | 49.3% | 57.4% | 55.1% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 620 | **51.1%** | 47.2%–55.1% | 46.8% | 51.6% | no | 0.2521 |
| Live, logistic, all sources (VADER) | 620 | **51.3%** | 47.4%–55.2% | 46.8% | 51.6% | no | 0.2547 |
| Live, logistic, all sources (FinBERT) | 620 | **52.3%** | 48.3%–56.2% | 46.8% | 51.6% | no | 0.2538 |
| Live, gradient boosting | 620 | **49.7%** | 45.7%–53.6% | 46.8% | 51.6% | no | 0.2540 |
| Live, ensemble | 620 | **51.3%** | 47.4%–55.2% | 46.8% | 51.6% | no | 0.2514 |
| Historical replay, logistic, price only | 10,368 | **50.9%** | 50.0%–51.9% | 52.2% | 49.7% | no | 0.2524 |
| Historical replay, logistic, all sources (VADER) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, gradient boosting | 9,778 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,778 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 620 | **54.5%** | 50.6%–58.4% | 45.3% | 48.1% | no | 0.2525 |
| Live, gradient boosting | 620 | **51.8%** | 47.8%–55.7% | 45.3% | 48.1% | no | 0.2490 |
| Live, ensemble | 620 | **54.4%** | 50.4%–58.3% | 45.3% | 48.1% | no | 0.2486 |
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
| under 40% | 45.7% (n=35) | 45.8% (n=96) | 46.9% (n=96) | 44.4% (n=9) | 39.1% (n=23) |
| 40–45% | 50.6% (n=77) | 42.1% (n=95) | 39.6% (n=96) | 36.2% (n=69) | 37.8% (n=82) |
| 45–48% | 42.1% (n=95) | 48.6% (n=72) | 50.0% (n=80) | 54.0% (n=87) | 49.0% (n=98) |
| 48–50% | 42.6% (n=68) | 47.4% (n=57) | 43.5% (n=62) | 47.3% (n=91) | 49.4% (n=89) |
| 50–52% | 51.9% (n=79) | 46.2% (n=52) | 52.6% (n=38) | 49.0% (n=104) | 45.2% (n=93) |
| 52–55% | 43.0% (n=135) | 39.8% (n=83) | 45.6% (n=79) | 46.2% (n=119) | 53.8% (n=117) |
| 55–60% | 53.1% (n=96) | 53.1% (n=96) | 47.4% (n=97) | 47.9% (n=96) | 46.7% (n=90) |
| 60% or more | 45.7% (n=35) | 52.2% (n=69) | 52.8% (n=72) | 42.2% (n=45) | 39.3% (n=28) |
| **Average gap** | **7.0 pts** | **6.6 pts** | **7.4 pts** | **6.8 pts** | **4.7 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 42.9% (n=98) | – | 44.4% (n=18) |
| 40–45% | 38.6% (n=114) | 0.0% (n=3) | 40.9% (n=88) |
| 45–48% | 43.5% (n=69) | 34.0% (n=50) | 40.4% (n=141) |
| 48–50% | 42.9% (n=56) | 45.9% (n=255) | 44.6% (n=101) |
| 50–52% | 49.1% (n=55) | 47.2% (n=301) | 48.4% (n=93) |
| 52–55% | 54.2% (n=72) | 45.5% (n=11) | 48.5% (n=97) |
| 55–60% | 42.1% (n=76) | – | 53.8% (n=78) |
| 60% or more | 53.8% (n=80) | – | 25.0% (n=4) |
| **Average gap** | **6.4 pts** | **4.5 pts** | **4.5 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 513 | 48.1% | -0.2% | -0.9% | -0.038 |
| FinBERT | 415 | 50.4% | -0.2% | -0.2% | +0.001 |

The two scorers agree on the direction of the mood on 62% of 630 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 62 | 41.9% | 50.0% | 50.0% | 45.2% | 48.4% | 53.2% |
| AMZN | 62 | 51.6% | 50.0% | 54.8% | 40.3% | 46.8% | 50.0% |
| GOOGL | 62 | 59.7% | 59.7% | 58.1% | 51.6% | 66.1% | 38.7% |
| JPM | 62 | 48.4% | 46.8% | 54.8% | 37.1% | 40.3% | 41.9% |
| META | 62 | 50.0% | 56.5% | 54.8% | 56.5% | 53.2% | 45.2% |
| MSFT | 62 | 43.5% | 50.0% | 50.0% | 58.1% | 46.8% | 45.2% |
| NVDA | 62 | 54.8% | 56.5% | 56.5% | 53.2% | 56.5% | 35.5% |
| TSLA | 62 | 53.2% | 54.8% | 54.8% | 45.2% | 53.2% | 53.2% |
| UNH | 62 | 53.2% | 38.7% | 37.1% | 54.8% | 46.8% | 48.4% |
| XOM | 62 | 54.8% | 50.0% | 51.6% | 54.8% | 54.8% | 56.5% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 62 | 53.2% | 45.2% | 56.5% | 59.7% |
| AMZN | 62 | 53.2% | 54.8% | 53.2% | 50.0% |
| GOOGL | 62 | 56.5% | 56.5% | 54.8% | 38.7% |
| JPM | 62 | 45.2% | 50.0% | 43.5% | 40.3% |
| META | 62 | 54.8% | 45.2% | 51.6% | 37.1% |
| MSFT | 62 | 56.5% | 46.8% | 56.5% | 40.3% |
| NVDA | 62 | 51.6% | 45.2% | 51.6% | 37.1% |
| TSLA | 62 | 54.8% | 62.9% | 56.5% | 51.6% |
| UNH | 62 | 58.1% | 58.1% | 58.1% | 43.5% |
| XOM | 62 | 61.3% | 53.2% | 61.3% | 54.8% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,099 | +21.3% | +4.5% | 0.32 | 50.2% |
| Top 3 by logistic, all sources (VADER) | 1,099 | +16.2% | +3.5% | 0.27 | 50.0% |
| Top 3 by logistic, all sources (FinBERT) | 1,099 | +18.5% | +4.0% | 0.30 | 50.0% |
| Top 3 by gradient boosting | 1,040 | +42.7% | +9.0% | 0.54 | 36.5% |
| Top 3 by ensemble | 1,040 | +2.1% | +0.5% | 0.12 | 45.7% |
| Buy every stock, every session | 1,099 | -17.5% | -4.3% | -0.16 | 51.9% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,099 | -30.3% | -7.9% | -0.50 | 46.7% |
| Top 3 by gradient boosting | 1,040 | -42.7% | -12.6% | -0.79 | 38.0% |
| Top 3 by ensemble | 1,040 | -19.1% | -5.0% | -0.25 | 46.1% |
| Every stock minus SPY | 1,099 | -59.0% | -18.5% | -2.67 | 41.6% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7762 |  |
| earnings | 10 | 0 | 400 |  |
| finbert | 10 | 0 | 525 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 1004 |  |
| macro_yahoo | 1 | 0 | 1090 |  |
| major_news | 10 | 0 | 999 |  |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11957 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 190 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-24 | 0 | 8 | 29 |
| MSFT | ok | 2026-12-24 | 0 | 8 | 33 |
| NVDA | ok | 2026-12-24 | 0 | 8 | 71 |
| AMZN | ok | 2026-12-24 | 0 | 8 | 48 |
| GOOGL | ok | 2026-12-24 | 0 | 8 | 37 |
| META | ok | 2026-12-24 | 0 | 8 | 42 |
| TSLA | ok | 2026-12-24 | 0 | 8 | 32 |
| JPM | ok | 2026-12-24 | 0 | 8 | 14 |
| XOM | ok | 2026-12-24 | 0 | 8 | 11 |
| UNH | ok | 2026-12-24 | 0 | 8 | 7 |

---

Educational project. Not financial advice.

# Stock prediction lab: latest report

Generated 2026-12-12 11:52 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | AAPL | **66.6%** | **Buy at open** | 65.8% | **Outperform** | 44 | positive (+0.06) | negative (-0.07) |
| 2 | TSLA | **64.1%** | **Buy at open** | 62.7% | **Outperform** | 48 | neutral (-0.03) | negative (-0.20) |
| 3 | UNH | **58.6%** | **Buy at open** | 54.4% | – | 6 | positive (+0.22) | negative (-0.09) |
| 4 | XOM | **55.1%** | Stay out | 65.3% | **Outperform** | 25 | positive (+0.19) | negative (-0.42) |
| 5 | AMZN | **53.7%** | Stay out | 50.2% | – | 51 | positive (+0.30) | positive (+0.08) |
| 6 | JPM | **51.8%** | Stay out | 53.9% | – | 27 | positive (+0.12) | neutral (-0.05) |
| 7 | NVDA | **48.9%** | Stay out | 51.3% | – | 88 | neutral (+0.00) | negative (-0.17) |
| 8 | META | **45.9%** | Stay out | 29.6% | – | 62 | positive (+0.18) | neutral (+0.03) |
| 9 | MSFT | **41.2%** | Stay out | 39.5% | – | 61 | positive (+0.16) | neutral (+0.01) |
| 10 | GOOGL | **22.4%** | Stay out | 45.9% | – | 58 | positive (+0.15) | negative (-0.26) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 57.0% | 67.0% | 66.6% | 65.8% | 49.6% | 50.3% | 58.3% | 58.0% |
| AMZN | 53.5% | 49.9% | 53.7% | 50.2% | 51.1% | 50.3% | 50.5% | 50.3% |
| GOOGL | 28.2% | 27.1% | 22.4% | 45.9% | 44.7% | 50.3% | 35.9% | 48.1% |
| JPM | 47.1% | 52.5% | 51.8% | 53.9% | 48.6% | 50.3% | 50.5% | 52.1% |
| META | 46.8% | 44.0% | 45.9% | 29.6% | 49.2% | 49.2% | 46.6% | 39.4% |
| MSFT | 45.2% | 40.2% | 41.2% | 39.5% | 48.5% | 50.3% | 44.4% | 44.9% |
| NVDA | 47.6% | 49.4% | 48.9% | 51.3% | 45.3% | 50.3% | 47.3% | 50.8% |
| TSLA | 54.9% | 63.0% | 64.1% | 62.7% | 46.2% | 50.3% | 54.6% | 56.5% |
| UNH | 53.1% | 58.9% | 58.6% | 54.4% | 47.3% | 50.3% | 53.1% | 52.3% |
| XOM | 49.2% | 50.7% | 55.1% | 65.3% | 48.4% | 50.3% | 49.5% | 57.8% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 540 | **50.4%** | 46.2%–54.6% | 45.0% | 50.9% | no | 0.2528 |
| Live, logistic, all sources (VADER) | 540 | **52.6%** | 48.4%–56.8% | 45.0% | 50.9% | no | 0.2534 |
| Live, logistic, all sources (FinBERT) | 540 | **53.1%** | 48.9%–57.4% | 45.0% | 50.9% | no | 0.2529 |
| Live, gradient boosting | 540 | **50.2%** | 46.0%–54.4% | 45.0% | 50.9% | no | 0.2534 |
| Live, ensemble | 540 | **51.3%** | 47.1%–55.5% | 45.0% | 50.9% | no | 0.2504 |
| Historical replay, logistic, price only | 10,358 | **50.9%** | 50.0%–51.9% | 52.2% | 49.8% | no | 0.2523 |
| Historical replay, logistic, all sources (VADER) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, gradient boosting | 9,768 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,768 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 540 | **54.8%** | 50.6%–59.0% | 45.7% | 47.8% | within noise | 0.2525 |
| Live, gradient boosting | 540 | **52.6%** | 48.4%–56.8% | 45.7% | 47.8% | no | 0.2490 |
| Live, ensemble | 540 | **54.6%** | 50.4%–58.8% | 45.7% | 47.8% | within noise | 0.2486 |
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
| under 40% | 42.9% (n=28) | 42.9% (n=84) | 43.0% (n=86) | 44.4% (n=9) | 33.3% (n=18) |
| 40–45% | 45.7% (n=70) | 44.2% (n=86) | 40.0% (n=85) | 28.1% (n=57) | 34.2% (n=76) |
| 45–48% | 42.5% (n=80) | 41.7% (n=60) | 47.0% (n=66) | 54.5% (n=77) | 48.3% (n=87) |
| 48–50% | 44.3% (n=61) | 40.4% (n=47) | 40.4% (n=57) | 44.0% (n=75) | 49.3% (n=73) |
| 50–52% | 47.8% (n=69) | 46.7% (n=45) | 53.1% (n=32) | 46.3% (n=95) | 41.2% (n=80) |
| 52–55% | 42.6% (n=122) | 37.8% (n=74) | 43.5% (n=69) | 46.7% (n=105) | 52.0% (n=100) |
| 55–60% | 53.1% (n=81) | 54.8% (n=84) | 46.9% (n=81) | 46.2% (n=78) | 46.8% (n=79) |
| 60% or more | 34.5% (n=29) | 50.0% (n=60) | 51.6% (n=64) | 43.2% (n=44) | 40.7% (n=27) |
| **Average gap** | **6.9 pts** | **7.5 pts** | **7.3 pts** | **8.9 pts** | **5.9 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 43.2% (n=81) | – | 50.0% (n=14) |
| 40–45% | 40.2% (n=102) | 0.0% (n=1) | 40.3% (n=77) |
| 45–48% | 42.4% (n=59) | 34.0% (n=47) | 40.8% (n=120) |
| 48–50% | 40.0% (n=45) | 45.0% (n=211) | 43.7% (n=87) |
| 50–52% | 49.0% (n=49) | 48.4% (n=273) | 48.8% (n=84) |
| 52–55% | 55.4% (n=65) | 50.0% (n=8) | 51.2% (n=84) |
| 55–60% | 44.8% (n=67) | – | 52.9% (n=70) |
| 60% or more | 52.8% (n=72) | – | 25.0% (n=4) |
| **Average gap** | **6.5 pts** | **4.1 pts** | **4.4 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 448 | 47.1% | -0.3% | -1.0% | -0.052 |
| FinBERT | 357 | 48.7% | -0.2% | -0.2% | +0.002 |

The two scorers agree on the direction of the mood on 60% of 550 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 54 | 40.7% | 50.0% | 50.0% | 42.6% | 48.1% | 53.7% |
| AMZN | 54 | 51.9% | 55.6% | 57.4% | 38.9% | 46.3% | 46.3% |
| GOOGL | 54 | 59.3% | 59.3% | 57.4% | 53.7% | 68.5% | 37.0% |
| JPM | 54 | 46.3% | 50.0% | 57.4% | 35.2% | 38.9% | 37.0% |
| META | 54 | 50.0% | 57.4% | 55.6% | 59.3% | 55.6% | 44.4% |
| MSFT | 54 | 40.7% | 48.1% | 48.1% | 59.3% | 42.6% | 44.4% |
| NVDA | 54 | 53.7% | 55.6% | 55.6% | 55.6% | 57.4% | 31.5% |
| TSLA | 54 | 51.9% | 53.7% | 53.7% | 48.1% | 51.9% | 51.9% |
| UNH | 54 | 53.7% | 42.6% | 40.7% | 55.6% | 48.1% | 48.1% |
| XOM | 54 | 55.6% | 53.7% | 55.6% | 53.7% | 55.6% | 55.6% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 54 | 59.3% | 48.1% | 63.0% | 61.1% |
| AMZN | 54 | 53.7% | 53.7% | 53.7% | 51.9% |
| GOOGL | 54 | 55.6% | 51.9% | 53.7% | 38.9% |
| JPM | 54 | 46.3% | 55.6% | 44.4% | 40.7% |
| META | 54 | 51.9% | 44.4% | 48.1% | 38.9% |
| MSFT | 54 | 51.9% | 48.1% | 51.9% | 44.4% |
| NVDA | 54 | 55.6% | 50.0% | 55.6% | 33.3% |
| TSLA | 54 | 53.7% | 61.1% | 55.6% | 53.7% |
| UNH | 54 | 61.1% | 57.4% | 61.1% | 40.7% |
| XOM | 54 | 59.3% | 55.6% | 59.3% | 53.7% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,090 | +20.3% | +4.4% | 0.31 | 50.3% |
| Top 3 by logistic, all sources (VADER) | 1,090 | +15.3% | +3.4% | 0.27 | 50.0% |
| Top 3 by logistic, all sources (FinBERT) | 1,090 | +17.4% | +3.8% | 0.29 | 49.9% |
| Top 3 by gradient boosting | 1,031 | +45.6% | +9.6% | 0.57 | 36.7% |
| Top 3 by ensemble | 1,031 | +1.2% | +0.3% | 0.11 | 45.6% |
| Buy every stock, every session | 1,090 | -18.2% | -4.5% | -0.17 | 51.8% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,090 | -29.0% | -7.6% | -0.48 | 46.8% |
| Top 3 by gradient boosting | 1,031 | -42.6% | -12.7% | -0.79 | 38.2% |
| Top 3 by ensemble | 1,031 | -18.0% | -4.7% | -0.23 | 46.2% |
| Every stock minus SPY | 1,090 | -58.3% | -18.3% | -2.63 | 41.7% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7786 |  |
| earnings | 10 | 0 | 500 |  |
| finbert | 10 | 0 | 556 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 1002 |  |
| macro_yahoo | 1 | 0 | 1090 |  |
| major_news | 10 | 0 | 1000 |  |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11957 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 298 |  |
| yahoo_rss | 10 | 0 | 186 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-11 | 0 | 8 | 44 |
| MSFT | ok | 2026-12-11 | 0 | 8 | 61 |
| NVDA | ok | 2026-12-11 | 0 | 8 | 88 |
| AMZN | ok | 2026-12-11 | 0 | 8 | 51 |
| GOOGL | ok | 2026-12-11 | 0 | 8 | 58 |
| META | ok | 2026-12-11 | 0 | 8 | 62 |
| TSLA | ok | 2026-12-11 | 0 | 8 | 48 |
| JPM | ok | 2026-12-11 | 0 | 8 | 27 |
| XOM | ok | 2026-12-11 | 0 | 8 | 25 |
| UNH | ok | 2026-12-11 | 0 | 8 | 6 |

---

Educational project. Not financial advice.

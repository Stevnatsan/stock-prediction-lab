# Stock prediction lab: latest report

Generated 2026-12-10 10:23 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | TSLA | **67.4%** | **Buy at open** | 65.3% | **Outperform** | 26 | neutral (+0.03) | negative (-0.30) |
| 2 | AAPL | **62.1%** | **Buy at open** | 61.0% | **Outperform** | 106 | neutral (+0.01) | neutral (-0.01) |
| 3 | XOM | **58.6%** | **Buy at open** | 43.2% | – | 12 | negative (-0.11) | neutral (+0.04) |
| 4 | UNH | **55.2%** | Stay out | 40.6% | – | 8 | positive (+0.12) | neutral (+0.04) |
| 5 | MSFT | **53.9%** | Stay out | 51.3% | – | 42 | positive (+0.15) | negative (-0.07) |
| 6 | NVDA | **49.7%** | Stay out | 48.4% | – | 77 | negative (-0.07) | negative (-0.21) |
| 7 | AMZN | **49.5%** | Stay out | 54.4% | **Outperform** | 50 | positive (+0.13) | neutral (-0.03) |
| 8 | META | **49.5%** | Stay out | 41.0% | – | 33 | neutral (+0.01) | negative (-0.22) |
| 9 | JPM | **41.4%** | Stay out | 42.1% | – | 22 | positive (+0.13) | negative (-0.08) |
| 10 | GOOGL | **38.6%** | Stay out | 45.5% | – | 37 | positive (+0.13) | neutral (-0.01) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 53.8% | 65.5% | 62.1% | 61.0% | 62.5% | 50.6% | 64.0% | 55.8% |
| AMZN | 52.2% | 51.1% | 49.5% | 54.4% | 60.9% | 50.2% | 56.0% | 52.3% |
| GOOGL | 39.9% | 39.1% | 38.6% | 45.5% | 64.9% | 50.3% | 52.0% | 47.9% |
| JPM | 46.1% | 42.2% | 41.4% | 42.1% | 63.8% | 50.1% | 53.0% | 46.1% |
| META | 48.9% | 50.5% | 49.5% | 41.0% | 60.6% | 49.9% | 55.6% | 45.5% |
| MSFT | 51.9% | 53.9% | 53.9% | 51.3% | 67.1% | 50.3% | 60.5% | 50.8% |
| NVDA | 48.6% | 49.3% | 49.7% | 48.4% | 62.2% | 49.6% | 55.7% | 49.0% |
| TSLA | 62.4% | 66.2% | 67.4% | 65.3% | 65.3% | 50.3% | 65.7% | 57.8% |
| UNH | 49.2% | 54.4% | 55.2% | 40.6% | 65.0% | 50.3% | 59.7% | 45.5% |
| XOM | 56.2% | 61.8% | 58.6% | 43.2% | 65.9% | 49.7% | 63.8% | 46.5% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 520 | **50.6%** | 46.3%–54.9% | 45.4% | 51.2% | no | 0.2516 |
| Live, logistic, all sources (VADER) | 520 | **53.5%** | 49.2%–57.7% | 45.4% | 51.2% | no | 0.2520 |
| Live, logistic, all sources (FinBERT) | 520 | **53.7%** | 49.4%–57.9% | 45.4% | 51.2% | no | 0.2516 |
| Live, gradient boosting | 520 | **51.0%** | 46.7%–55.3% | 45.4% | 51.2% | no | 0.2505 |
| Live, ensemble | 520 | **52.7%** | 48.4%–57.0% | 45.4% | 51.2% | no | 0.2483 |
| Historical replay, logistic, price only | 10,358 | **50.9%** | 50.0%–51.9% | 52.2% | 49.8% | no | 0.2523 |
| Historical replay, logistic, all sources (VADER) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, gradient boosting | 9,768 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,768 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 520 | **54.4%** | 50.1%–58.7% | 45.2% | 48.3% | no | 0.2528 |
| Live, gradient boosting | 520 | **53.3%** | 49.0%–57.6% | 45.2% | 48.3% | no | 0.2489 |
| Live, ensemble | 520 | **54.6%** | 50.3%–58.9% | 45.2% | 48.3% | no | 0.2488 |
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
| under 40% | 40.0% (n=25) | 42.0% (n=81) | 42.9% (n=84) | 44.4% (n=9) | 33.3% (n=18) |
| 40–45% | 44.9% (n=69) | 44.7% (n=85) | 39.8% (n=83) | 28.1% (n=57) | 33.3% (n=75) |
| 45–48% | 42.3% (n=78) | 40.7% (n=59) | 46.2% (n=65) | 54.5% (n=77) | 47.7% (n=86) |
| 48–50% | 47.4% (n=57) | 40.0% (n=45) | 41.5% (n=53) | 43.1% (n=72) | 47.9% (n=71) |
| 50–52% | 47.8% (n=67) | 48.8% (n=43) | 53.1% (n=32) | 45.7% (n=94) | 41.2% (n=80) |
| 52–55% | 43.1% (n=116) | 39.1% (n=69) | 45.3% (n=64) | 45.5% (n=101) | 53.2% (n=94) |
| 55–60% | 53.8% (n=80) | 54.3% (n=81) | 47.4% (n=78) | 46.1% (n=76) | 49.3% (n=73) |
| 60% or more | 35.7% (n=28) | 52.6% (n=57) | 52.5% (n=61) | 55.9% (n=34) | 47.8% (n=23) |
| **Average gap** | **6.1 pts** | **7.0 pts** | **6.7 pts** | **8.3 pts** | **5.1 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 41.8% (n=79) | – | 50.0% (n=14) |
| 40–45% | 40.2% (n=97) | 0.0% (n=1) | 38.7% (n=75) |
| 45–48% | 42.1% (n=57) | 34.0% (n=47) | 40.7% (n=113) |
| 48–50% | 41.9% (n=43) | 43.4% (n=198) | 43.4% (n=83) |
| 50–52% | 47.8% (n=46) | 48.5% (n=266) | 49.4% (n=83) |
| 52–55% | 54.7% (n=64) | 50.0% (n=8) | 50.6% (n=83) |
| 55–60% | 44.8% (n=67) | – | 50.8% (n=65) |
| 60% or more | 50.7% (n=67) | – | 25.0% (n=4) |
| **Average gap** | **6.4 pts** | **4.6 pts** | **5.0 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 433 | 47.1% | -0.3% | -1.0% | -0.050 |
| FinBERT | 346 | 48.8% | -0.2% | -0.2% | -0.000 |

The two scorers agree on the direction of the mood on 62% of 530 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 52 | 42.3% | 51.9% | 51.9% | 42.3% | 50.0% | 55.8% |
| AMZN | 52 | 51.9% | 55.8% | 55.8% | 40.4% | 46.2% | 46.2% |
| GOOGL | 52 | 59.6% | 59.6% | 57.7% | 53.8% | 71.2% | 36.5% |
| JPM | 52 | 46.2% | 50.0% | 57.7% | 36.5% | 40.4% | 36.5% |
| META | 52 | 48.1% | 57.7% | 53.8% | 59.6% | 55.8% | 44.2% |
| MSFT | 52 | 42.3% | 50.0% | 50.0% | 59.6% | 44.2% | 44.2% |
| NVDA | 52 | 53.8% | 55.8% | 55.8% | 55.8% | 59.6% | 30.8% |
| TSLA | 52 | 51.9% | 53.8% | 53.8% | 48.1% | 51.9% | 51.9% |
| UNH | 52 | 51.9% | 44.2% | 42.3% | 57.7% | 50.0% | 50.0% |
| XOM | 52 | 57.7% | 55.8% | 57.7% | 55.8% | 57.7% | 57.7% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 52 | 59.6% | 46.2% | 63.5% | 61.5% |
| AMZN | 52 | 51.9% | 53.8% | 51.9% | 50.0% |
| GOOGL | 52 | 55.8% | 53.8% | 53.8% | 38.5% |
| JPM | 52 | 44.2% | 57.7% | 44.2% | 40.4% |
| META | 52 | 51.9% | 46.2% | 50.0% | 36.5% |
| MSFT | 52 | 53.8% | 50.0% | 53.8% | 44.2% |
| NVDA | 52 | 55.8% | 50.0% | 55.8% | 32.7% |
| TSLA | 52 | 51.9% | 61.5% | 53.8% | 51.9% |
| UNH | 52 | 59.6% | 57.7% | 59.6% | 42.3% |
| XOM | 52 | 59.6% | 55.8% | 59.6% | 53.8% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,088 | +22.3% | +4.8% | 0.33 | 50.4% |
| Top 3 by logistic, all sources (VADER) | 1,088 | +16.5% | +3.6% | 0.28 | 50.0% |
| Top 3 by logistic, all sources (FinBERT) | 1,088 | +17.1% | +3.7% | 0.29 | 49.9% |
| Top 3 by gradient boosting | 1,029 | +47.4% | +10.0% | 0.58 | 36.8% |
| Top 3 by ensemble | 1,029 | +3.0% | +0.7% | 0.13 | 45.7% |
| Buy every stock, every session | 1,088 | -16.7% | -4.2% | -0.15 | 51.8% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,088 | -29.2% | -7.7% | -0.48 | 46.8% |
| Top 3 by gradient boosting | 1,029 | -42.6% | -12.7% | -0.79 | 38.3% |
| Top 3 by ensemble | 1,029 | -18.3% | -4.8% | -0.23 | 46.2% |
| Every stock minus SPY | 1,088 | -58.2% | -18.3% | -2.62 | 41.7% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7786 |  |
| earnings | 10 | 0 | 500 |  |
| finbert | 10 | 0 | 715 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 992 |  |
| macro_yahoo | 1 | 0 | 1090 |  |
| major_news | 10 | 0 | 1000 |  |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11946 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 294 |  |
| yahoo_rss | 10 | 0 | 172 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-09 | 0 | 8 | 106 |
| MSFT | ok | 2026-12-09 | 0 | 8 | 42 |
| NVDA | ok | 2026-12-09 | 0 | 8 | 77 |
| AMZN | ok | 2026-12-09 | 0 | 8 | 50 |
| GOOGL | ok | 2026-12-09 | 0 | 8 | 37 |
| META | ok | 2026-12-09 | 0 | 8 | 33 |
| TSLA | ok | 2026-12-09 | 0 | 8 | 26 |
| JPM | ok | 2026-12-09 | 0 | 8 | 22 |
| XOM | ok | 2026-12-09 | 0 | 8 | 12 |
| UNH | ok | 2026-12-09 | 0 | 8 | 8 |

---

Educational project. Not financial advice.

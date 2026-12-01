# Stock prediction lab: latest report

Generated 2026-12-01 10:55 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | TSLA | **52.3%** | **Buy at open** | 38.8% | – | 47 | positive (+0.21) | positive (+0.12) |
| 2 | AMZN | **51.5%** | Stay out | 49.0% | – | 54 | positive (+0.17) | neutral (+0.05) |
| 3 | MSFT | **50.9%** | Stay out | 41.4% | – | 30 | positive (+0.15) | neutral (-0.04) |
| 4 | UNH | **50.1%** | Stay out | 49.5% | – | 16 | positive (+0.17) | positive (+0.17) |
| 5 | NVDA | **49.8%** | Stay out | 36.8% | – | 70 | neutral (+0.04) | neutral (+0.03) |
| 6 | JPM | **49.4%** | Stay out | 55.1% | **Outperform** | 27 | positive (+0.17) | positive (+0.07) |
| 7 | META | **48.9%** | Stay out | 54.4% | **Outperform** | 36 | positive (+0.13) | neutral (-0.01) |
| 8 | XOM | **47.9%** | Stay out | 54.5% | **Outperform** | 31 | positive (+0.20) | neutral (+0.01) |
| 9 | GOOGL | **46.9%** | Stay out | 46.5% | – | 57 | positive (+0.19) | positive (+0.15) |
| 10 | AAPL | **43.6%** | Stay out | 42.0% | – | 48 | positive (+0.20) | positive (+0.13) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 50.3% | 43.0% | 46.9% | 42.0% | 44.2% | 44.7% | 43.6% | 43.4% |
| AMZN | 47.7% | 56.1% | 54.4% | 49.0% | 46.9% | 45.5% | 51.5% | 47.2% |
| GOOGL | 44.9% | 47.4% | 49.0% | 46.5% | 46.4% | 48.2% | 46.9% | 47.3% |
| JPM | 54.2% | 51.0% | 52.7% | 55.1% | 47.9% | 46.0% | 49.4% | 50.6% |
| META | 52.9% | 50.9% | 51.6% | 54.4% | 46.8% | 49.1% | 48.9% | 51.8% |
| MSFT | 56.6% | 54.1% | 52.6% | 41.4% | 47.7% | 46.0% | 50.9% | 43.7% |
| NVDA | 62.0% | 53.5% | 56.1% | 36.8% | 46.0% | 47.3% | 49.8% | 42.0% |
| TSLA | 54.2% | 51.2% | 50.7% | 38.8% | 53.4% | 47.5% | 52.3% | 43.2% |
| UNH | 45.7% | 53.7% | 54.1% | 49.5% | 46.5% | 46.4% | 50.1% | 48.0% |
| XOM | 43.0% | 47.1% | 47.8% | 54.5% | 48.8% | 47.4% | 47.9% | 51.0% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 460 | **51.1%** | 46.5%–55.7% | 45.4% | 52.0% | no | 0.2507 |
| Live, logistic, all sources (VADER) | 460 | **53.9%** | 49.4%–58.5% | 45.4% | 52.0% | no | 0.2506 |
| Live, logistic, all sources (FinBERT) | 460 | **54.3%** | 49.8%–58.9% | 45.4% | 52.0% | no | 0.2502 |
| Live, gradient boosting | 460 | **51.5%** | 47.0%–56.1% | 45.4% | 52.0% | no | 0.2497 |
| Live, ensemble | 460 | **53.5%** | 48.9%–58.0% | 45.4% | 52.0% | no | 0.2472 |
| Historical replay, logistic, price only | 10,348 | **51.0%** | 50.0%–51.9% | 52.2% | 49.8% | no | 0.2523 |
| Historical replay, logistic, all sources (VADER) | 10,348 | **50.4%** | 49.4%–51.4% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,348 | **50.4%** | 49.4%–51.4% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, gradient boosting | 9,758 | **50.1%** | 49.1%–51.1% | 52.4% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,758 | **51.5%** | 50.5%–52.5% | 52.4% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 460 | **54.3%** | 49.8%–58.9% | 46.5% | 47.6% | within noise | 0.2539 |
| Live, gradient boosting | 460 | **52.4%** | 47.8%–57.0% | 46.5% | 47.6% | no | 0.2494 |
| Live, ensemble | 460 | **54.1%** | 49.6%–58.7% | 46.5% | 47.6% | within noise | 0.2495 |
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
| 40–45% | 43.9% (n=57) | 42.7% (n=75) | 41.1% (n=73) | 26.8% (n=56) | 28.4% (n=67) |
| 45–48% | 40.9% (n=66) | 42.9% (n=49) | 47.4% (n=57) | 53.7% (n=67) | 47.1% (n=70) |
| 48–50% | 49.1% (n=55) | 40.0% (n=45) | 37.8% (n=45) | 45.5% (n=66) | 51.6% (n=62) |
| 50–52% | 47.5% (n=59) | 51.4% (n=35) | 51.7% (n=29) | 47.6% (n=84) | 44.3% (n=70) |
| 52–55% | 42.6% (n=101) | 39.0% (n=59) | 47.2% (n=53) | 40.5% (n=79) | 53.0% (n=83) |
| 55–60% | 56.3% (n=71) | 52.7% (n=74) | 47.9% (n=73) | 51.5% (n=66) | 49.3% (n=67) |
| 60% or more | 37.0% (n=27) | 54.5% (n=55) | 53.4% (n=58) | 54.5% (n=33) | 47.8% (n=23) |
| **Average gap** | **5.6 pts** | **6.3 pts** | **6.1 pts** | **7.9 pts** | **5.7 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 42.2% (n=64) | – | 41.7% (n=12) |
| 40–45% | 42.5% (n=87) | – | 42.6% (n=61) |
| 45–48% | 41.5% (n=53) | 36.1% (n=36) | 40.4% (n=99) |
| 48–50% | 44.4% (n=36) | 45.3% (n=179) | 46.7% (n=75) |
| 50–52% | 55.3% (n=38) | 49.2% (n=238) | 53.6% (n=69) |
| 52–55% | 57.1% (n=56) | 42.9% (n=7) | 50.0% (n=78) |
| 55–60% | 44.4% (n=63) | – | 50.0% (n=62) |
| 60% or more | 49.2% (n=63) | – | 25.0% (n=4) |
| **Average gap** | **6.7 pts** | **3.4 pts** | **4.2 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 386 | 48.2% | -0.3% | -1.7% | -0.039 |
| FinBERT | 308 | 49.0% | -0.2% | -0.3% | +0.023 |

The two scorers agree on the direction of the mood on 62% of 470 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 46 | 41.3% | 54.3% | 54.3% | 41.3% | 52.2% | 56.5% |
| AMZN | 46 | 56.5% | 56.5% | 56.5% | 43.5% | 45.7% | 45.7% |
| GOOGL | 46 | 63.0% | 60.9% | 58.7% | 58.7% | 73.9% | 37.0% |
| JPM | 46 | 45.7% | 50.0% | 58.7% | 34.8% | 39.1% | 37.0% |
| META | 46 | 45.7% | 56.5% | 54.3% | 58.7% | 56.5% | 43.5% |
| MSFT | 46 | 45.7% | 50.0% | 50.0% | 60.9% | 45.7% | 45.7% |
| NVDA | 46 | 58.7% | 58.7% | 58.7% | 54.3% | 60.9% | 28.3% |
| TSLA | 46 | 50.0% | 54.3% | 54.3% | 50.0% | 52.2% | 52.2% |
| UNH | 46 | 50.0% | 45.7% | 43.5% | 60.9% | 54.3% | 52.2% |
| XOM | 46 | 54.3% | 52.2% | 54.3% | 52.2% | 54.3% | 56.5% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 46 | 60.9% | 45.7% | 65.2% | 65.2% |
| AMZN | 46 | 50.0% | 54.3% | 50.0% | 47.8% |
| GOOGL | 46 | 54.3% | 58.7% | 52.2% | 41.3% |
| JPM | 46 | 43.5% | 56.5% | 43.5% | 41.3% |
| META | 46 | 54.3% | 43.5% | 50.0% | 37.0% |
| MSFT | 46 | 52.2% | 50.0% | 52.2% | 45.7% |
| NVDA | 46 | 56.5% | 45.7% | 56.5% | 30.4% |
| TSLA | 46 | 54.3% | 63.0% | 54.3% | 52.2% |
| UNH | 46 | 54.3% | 52.2% | 54.3% | 47.8% |
| XOM | 46 | 63.0% | 54.3% | 63.0% | 56.5% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,081 | +27.3% | +5.8% | 0.37 | 50.6% |
| Top 3 by logistic, all sources (VADER) | 1,081 | +19.8% | +4.3% | 0.31 | 50.2% |
| Top 3 by logistic, all sources (FinBERT) | 1,081 | +20.2% | +4.4% | 0.32 | 50.1% |
| Top 3 by gradient boosting | 1,022 | +47.7% | +10.1% | 0.58 | 36.6% |
| Top 3 by ensemble | 1,022 | +4.1% | +1.0% | 0.15 | 45.8% |
| Buy every stock, every session | 1,081 | -15.5% | -3.9% | -0.13 | 51.9% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,081 | -26.9% | -7.1% | -0.44 | 46.8% |
| Top 3 by gradient boosting | 1,022 | -43.6% | -13.2% | -0.82 | 38.5% |
| Top 3 by ensemble | 1,022 | -17.2% | -4.5% | -0.22 | 46.2% |
| Every stock minus SPY | 1,081 | -57.2% | -17.9% | -2.57 | 41.9% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7786 |  |
| earnings | 10 | 0 | 500 |  |
| finbert | 10 | 0 | 1173 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 874 |  |
| macro_yahoo | 1 | 0 | 1090 |  |
| major_news | 10 | 0 | 999 |  |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11946 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 181 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-11-30 | 0 | 8 | 48 |
| MSFT | ok | 2026-11-30 | 0 | 8 | 30 |
| NVDA | ok | 2026-11-30 | 0 | 8 | 70 |
| AMZN | ok | 2026-11-30 | 0 | 8 | 54 |
| GOOGL | ok | 2026-11-30 | 0 | 8 | 57 |
| META | ok | 2026-11-30 | 0 | 8 | 36 |
| TSLA | ok | 2026-11-30 | 0 | 8 | 47 |
| JPM | ok | 2026-11-30 | 0 | 8 | 27 |
| XOM | ok | 2026-11-30 | 0 | 8 | 31 |
| UNH | ok | 2026-11-30 | 0 | 8 | 16 |

---

Educational project. Not financial advice.

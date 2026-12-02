# Stock prediction lab: latest report

Generated 2026-12-02 22:43 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | XOM | **53.7%** | **Buy at open** | 51.7% | – | 21 | positive (+0.15) | positive (+0.17) |
| 2 | AAPL | **51.4%** | Stay out | 53.0% | **Outperform** | 60 | positive (+0.12) | neutral (+0.00) |
| 3 | AMZN | **51.2%** | Stay out | 48.4% | – | 69 | positive (+0.13) | neutral (+0.03) |
| 4 | MSFT | **49.7%** | Stay out | 44.7% | – | 66 | positive (+0.06) | negative (-0.19) |
| 5 | META | **48.6%** | Stay out | 50.8% | – | 50 | positive (+0.12) | neutral (-0.03) |
| 6 | JPM | **47.8%** | Stay out | 51.1% | – | 37 | positive (+0.10) | positive (+0.11) |
| 7 | GOOGL | **45.6%** | Stay out | 44.5% | – | 53 | positive (+0.07) | neutral (-0.02) |
| 8 | UNH | **44.1%** | Stay out | 38.5% | – | 11 | positive (+0.12) | positive (+0.33) |
| 9 | TSLA | **44.1%** | Stay out | 45.1% | – | 47 | neutral (+0.03) | neutral (+0.01) |
| 10 | NVDA | **40.4%** | Stay out | 26.7% | – | 90 | negative (-0.06) | negative (-0.20) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 52.2% | 51.5% | 52.5% | 53.0% | 51.3% | 50.3% | 51.4% | 51.6% |
| AMZN | 45.9% | 55.5% | 52.8% | 48.4% | 46.9% | 50.4% | 51.2% | 49.4% |
| GOOGL | 44.5% | 40.8% | 41.8% | 44.5% | 50.5% | 51.1% | 45.6% | 47.8% |
| JPM | 51.0% | 43.8% | 46.3% | 51.1% | 51.9% | 50.5% | 47.8% | 50.8% |
| META | 53.4% | 47.5% | 47.5% | 50.8% | 49.7% | 49.9% | 48.6% | 50.4% |
| MSFT | 56.0% | 47.2% | 47.6% | 44.7% | 52.2% | 50.5% | 49.7% | 47.6% |
| NVDA | 47.1% | 28.4% | 29.9% | 26.7% | 52.4% | 50.5% | 40.4% | 38.6% |
| TSLA | 42.7% | 38.4% | 39.3% | 45.1% | 49.8% | 50.2% | 44.1% | 47.6% |
| UNH | 45.8% | 40.5% | 41.8% | 38.5% | 47.7% | 48.8% | 44.1% | 43.7% |
| XOM | 54.6% | 53.1% | 53.2% | 51.7% | 54.3% | 49.9% | 53.7% | 50.8% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 470 | **51.1%** | 46.5%–55.6% | 45.5% | 52.1% | no | 0.2510 |
| Live, logistic, all sources (VADER) | 470 | **53.6%** | 49.1%–58.1% | 45.5% | 52.1% | no | 0.2508 |
| Live, logistic, all sources (FinBERT) | 470 | **54.0%** | 49.5%–58.5% | 45.5% | 52.1% | no | 0.2504 |
| Live, gradient boosting | 470 | **51.7%** | 47.2%–56.2% | 45.5% | 52.1% | no | 0.2497 |
| Live, ensemble | 470 | **53.4%** | 48.9%–57.9% | 45.5% | 52.1% | no | 0.2474 |
| Historical replay, logistic, price only | 10,358 | **50.9%** | 50.0%–51.9% | 52.2% | 49.8% | no | 0.2523 |
| Historical replay, logistic, all sources (VADER) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, gradient boosting | 9,768 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,768 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 470 | **54.3%** | 49.8%–58.8% | 46.4% | 48.1% | within noise | 0.2537 |
| Live, gradient boosting | 470 | **52.6%** | 48.0%–57.1% | 46.4% | 48.1% | no | 0.2491 |
| Live, ensemble | 470 | **54.0%** | 49.5%–58.5% | 46.4% | 48.1% | within noise | 0.2493 |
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

The two scorers agree on the direction of the mood on 62% of 480 stock-days with headlines.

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
| Top 3 by logistic, price only | 1,083 | +24.9% | +5.3% | 0.35 | 50.5% |
| Top 3 by logistic, all sources (VADER) | 1,083 | +18.7% | +4.1% | 0.30 | 50.1% |
| Top 3 by logistic, all sources (FinBERT) | 1,083 | +19.7% | +4.3% | 0.31 | 50.1% |
| Top 3 by gradient boosting | 1,024 | +50.7% | +10.6% | 0.61 | 36.6% |
| Top 3 by ensemble | 1,024 | +5.0% | +1.2% | 0.16 | 45.8% |
| Buy every stock, every session | 1,083 | -15.7% | -3.9% | -0.13 | 51.9% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,083 | -27.6% | -7.2% | -0.45 | 46.7% |
| Top 3 by gradient boosting | 1,024 | -43.6% | -13.1% | -0.82 | 38.4% |
| Top 3 by ensemble | 1,024 | -17.6% | -4.7% | -0.22 | 46.1% |
| Every stock minus SPY | 1,083 | -57.5% | -18.1% | -2.59 | 41.8% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7786 |  |
| earnings | 10 | 0 | 500 |  |
| finbert | 10 | 0 | 413 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 933 |  |
| macro_yahoo | 1 | 0 | 1090 |  |
| major_news | 10 | 0 | 1000 |  |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11957 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 177 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-02 | 0 | 0 | 60 |
| MSFT | ok | 2026-12-02 | 0 | 0 | 66 |
| NVDA | ok | 2026-12-02 | 0 | 0 | 90 |
| AMZN | ok | 2026-12-02 | 0 | 0 | 69 |
| GOOGL | ok | 2026-12-02 | 0 | 0 | 53 |
| META | ok | 2026-12-02 | 0 | 0 | 50 |
| TSLA | ok | 2026-12-02 | 0 | 0 | 47 |
| JPM | ok | 2026-12-02 | 0 | 0 | 37 |
| XOM | ok | 2026-12-02 | 0 | 0 | 21 |
| UNH | ok | 2026-12-02 | 0 | 0 | 11 |

---

Educational project. Not financial advice.

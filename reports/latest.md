# Stock prediction lab: latest report

Generated 2026-12-09 06:44 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | AAPL | **64.9%** | **Buy at open** | 58.2% | **Outperform** | 50 | neutral (+0.03) | negative (-0.05) |
| 2 | XOM | **59.4%** | **Buy at open** | 50.9% | – | 9 | negative (-0.11) | neutral (-0.01) |
| 3 | TSLA | **55.2%** | **Buy at open** | 62.7% | **Outperform** | 49 | negative (-0.07) | negative (-0.21) |
| 4 | META | **52.9%** | Stay out | 37.3% | – | 52 | positive (+0.11) | positive (+0.14) |
| 5 | AMZN | **50.8%** | Stay out | 52.0% | **Outperform** | 60 | positive (+0.17) | positive (+0.22) |
| 6 | UNH | **45.3%** | Stay out | 43.0% | – | 10 | positive (+0.06) | negative (-0.24) |
| 7 | NVDA | **41.8%** | Stay out | 43.3% | – | 82 | neutral (-0.04) | negative (-0.24) |
| 8 | GOOGL | **38.8%** | Stay out | 40.4% | – | 30 | positive (+0.08) | positive (+0.21) |
| 9 | JPM | **31.6%** | Stay out | 39.4% | – | 38 | positive (+0.08) | negative (-0.10) |
| 10 | MSFT | **29.7%** | Stay out | 35.3% | – | 68 | positive (+0.18) | neutral (+0.03) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 55.4% | 64.9% | 61.6% | 58.2% | 49.6% | 47.6% | 57.3% | 52.9% |
| AMZN | 51.9% | 50.8% | 46.6% | 52.0% | 50.0% | 49.6% | 50.4% | 50.8% |
| GOOGL | 41.7% | 38.8% | 44.2% | 40.4% | 51.5% | 50.0% | 45.2% | 45.2% |
| JPM | 43.2% | 31.6% | 30.9% | 39.4% | 51.8% | 51.2% | 41.7% | 45.3% |
| META | 47.6% | 52.9% | 53.0% | 37.3% | 49.3% | 46.1% | 51.1% | 41.7% |
| MSFT | 40.9% | 29.7% | 30.0% | 35.3% | 51.8% | 48.1% | 40.8% | 41.7% |
| NVDA | 42.9% | 41.8% | 42.1% | 43.3% | 52.2% | 52.5% | 47.0% | 47.9% |
| TSLA | 55.9% | 55.2% | 56.1% | 62.7% | 51.9% | 51.9% | 53.5% | 57.3% |
| UNH | 47.9% | 45.3% | 46.3% | 43.0% | 52.7% | 48.5% | 49.0% | 45.7% |
| XOM | 59.3% | 59.4% | 59.4% | 50.9% | 54.6% | 50.7% | 57.0% | 50.8% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 510 | **50.8%** | 46.4%–55.1% | 45.5% | 51.8% | no | 0.2515 |
| Live, logistic, all sources (VADER) | 510 | **53.9%** | 49.6%–58.2% | 45.5% | 51.8% | no | 0.2515 |
| Live, logistic, all sources (FinBERT) | 510 | **53.9%** | 49.6%–58.2% | 45.5% | 51.8% | no | 0.2512 |
| Live, gradient boosting | 510 | **50.8%** | 46.4%–55.1% | 45.5% | 51.8% | no | 0.2506 |
| Live, ensemble | 510 | **53.1%** | 48.8%–57.5% | 45.5% | 51.8% | no | 0.2481 |
| Historical replay, logistic, price only | 10,358 | **50.9%** | 50.0%–51.9% | 52.2% | 49.8% | no | 0.2523 |
| Historical replay, logistic, all sources (VADER) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, gradient boosting | 9,768 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,768 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 510 | **54.7%** | 50.4%–59.0% | 45.7% | 48.6% | within noise | 0.2528 |
| Live, gradient boosting | 510 | **52.9%** | 48.6%–57.3% | 45.7% | 48.6% | no | 0.2491 |
| Live, ensemble | 510 | **54.9%** | 50.6%–59.2% | 45.7% | 48.6% | within noise | 0.2488 |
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
| under 40% | 40.0% (n=25) | 42.3% (n=78) | 42.7% (n=82) | 44.4% (n=9) | 33.3% (n=18) |
| 40–45% | 44.6% (n=65) | 44.0% (n=84) | 39.5% (n=81) | 28.1% (n=57) | 32.9% (n=73) |
| 45–48% | 42.1% (n=76) | 39.7% (n=58) | 46.0% (n=63) | 54.5% (n=77) | 47.6% (n=84) |
| 48–50% | 47.4% (n=57) | 40.0% (n=45) | 41.5% (n=53) | 44.3% (n=70) | 47.1% (n=70) |
| 50–52% | 48.5% (n=66) | 50.0% (n=42) | 53.1% (n=32) | 47.2% (n=89) | 42.3% (n=78) |
| 52–55% | 43.1% (n=116) | 39.7% (n=68) | 46.0% (n=63) | 43.9% (n=98) | 53.8% (n=93) |
| 55–60% | 54.5% (n=77) | 54.4% (n=79) | 47.4% (n=76) | 46.1% (n=76) | 49.3% (n=71) |
| 60% or more | 35.7% (n=28) | 53.6% (n=56) | 53.3% (n=60) | 55.9% (n=34) | 47.8% (n=23) |
| **Average gap** | **5.9 pts** | **6.7 pts** | **6.6 pts** | **8.2 pts** | **5.1 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 42.1% (n=76) | – | 50.0% (n=14) |
| 40–45% | 40.4% (n=94) | 0.0% (n=1) | 39.7% (n=73) |
| 45–48% | 42.1% (n=57) | 35.6% (n=45) | 40.4% (n=109) |
| 48–50% | 41.9% (n=43) | 44.1% (n=195) | 43.4% (n=83) |
| 50–52% | 48.9% (n=45) | 48.9% (n=262) | 50.6% (n=81) |
| 52–55% | 55.6% (n=63) | 42.9% (n=7) | 51.2% (n=82) |
| 55–60% | 45.5% (n=66) | – | 51.6% (n=64) |
| 60% or more | 51.5% (n=66) | – | 25.0% (n=4) |
| **Average gap** | **6.3 pts** | **4.1 pts** | **4.5 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 425 | 47.3% | -0.3% | -0.9% | -0.051 |
| FinBERT | 338 | 49.4% | -0.2% | -0.2% | +0.009 |

The two scorers agree on the direction of the mood on 62% of 520 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 51 | 43.1% | 52.9% | 52.9% | 41.2% | 51.0% | 56.9% |
| AMZN | 51 | 52.9% | 56.9% | 54.9% | 41.2% | 47.1% | 47.1% |
| GOOGL | 51 | 58.8% | 58.8% | 56.9% | 54.9% | 70.6% | 37.3% |
| JPM | 51 | 47.1% | 51.0% | 58.8% | 35.3% | 41.2% | 35.3% |
| META | 51 | 47.1% | 58.8% | 54.9% | 58.8% | 56.9% | 45.1% |
| MSFT | 51 | 41.2% | 49.0% | 49.0% | 60.8% | 43.1% | 45.1% |
| NVDA | 51 | 54.9% | 56.9% | 56.9% | 54.9% | 60.8% | 29.4% |
| TSLA | 51 | 52.9% | 54.9% | 54.9% | 49.0% | 52.9% | 52.9% |
| UNH | 51 | 52.9% | 45.1% | 43.1% | 56.9% | 51.0% | 49.0% |
| XOM | 51 | 56.9% | 54.9% | 56.9% | 54.9% | 56.9% | 56.9% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 51 | 60.8% | 45.1% | 64.7% | 62.7% |
| AMZN | 51 | 52.9% | 52.9% | 52.9% | 51.0% |
| GOOGL | 51 | 54.9% | 54.9% | 52.9% | 39.2% |
| JPM | 51 | 45.1% | 56.9% | 45.1% | 39.2% |
| META | 51 | 51.0% | 45.1% | 49.0% | 37.3% |
| MSFT | 51 | 52.9% | 49.0% | 52.9% | 45.1% |
| NVDA | 51 | 56.9% | 49.0% | 56.9% | 31.4% |
| TSLA | 51 | 52.9% | 62.7% | 54.9% | 52.9% |
| UNH | 51 | 58.8% | 56.9% | 58.8% | 43.1% |
| XOM | 51 | 60.8% | 56.9% | 60.8% | 54.9% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,087 | +23.6% | +5.0% | 0.34 | 50.4% |
| Top 3 by logistic, all sources (VADER) | 1,087 | +17.8% | +3.9% | 0.29 | 50.0% |
| Top 3 by logistic, all sources (FinBERT) | 1,087 | +18.4% | +4.0% | 0.30 | 50.0% |
| Top 3 by gradient boosting | 1,028 | +47.5% | +10.0% | 0.59 | 36.8% |
| Top 3 by ensemble | 1,028 | +4.1% | +1.0% | 0.15 | 45.7% |
| Buy every stock, every session | 1,087 | -16.3% | -4.0% | -0.14 | 51.9% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,087 | -27.8% | -7.3% | -0.45 | 46.8% |
| Top 3 by gradient boosting | 1,028 | -43.6% | -13.1% | -0.82 | 38.2% |
| Top 3 by ensemble | 1,028 | -16.4% | -4.3% | -0.20 | 46.2% |
| Every stock minus SPY | 1,087 | -57.8% | -18.1% | -2.60 | 41.8% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7786 |  |
| earnings | 10 | 0 | 500 |  |
| finbert | 10 | 0 | 813 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 995 |  |
| macro_yahoo | 1 | 0 | 1089 |  |
| major_news | 10 | 0 | 1000 |  |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11946 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 185 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-08 | 0 | 8 | 50 |
| MSFT | ok | 2026-12-08 | 0 | 8 | 68 |
| NVDA | ok | 2026-12-08 | 0 | 8 | 82 |
| AMZN | ok | 2026-12-08 | 0 | 8 | 60 |
| GOOGL | ok | 2026-12-08 | 0 | 8 | 30 |
| META | ok | 2026-12-08 | 0 | 8 | 52 |
| TSLA | ok | 2026-12-08 | 0 | 8 | 49 |
| JPM | ok | 2026-12-08 | 0 | 8 | 38 |
| XOM | ok | 2026-12-08 | 0 | 8 | 9 |
| UNH | ok | 2026-12-08 | 0 | 8 | 10 |

---

Educational project. Not financial advice.

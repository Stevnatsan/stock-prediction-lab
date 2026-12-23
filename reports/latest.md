# Stock prediction lab: latest report

Generated 2026-12-23 07:14 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | XOM | **57.3%** | **Buy at open** | 52.2% | **Outperform** | 22 | positive (+0.24) | positive (+0.13) |
| 2 | JPM | **55.1%** | **Buy at open** | 50.6% | – | 27 | positive (+0.19) | positive (+0.30) |
| 3 | MSFT | **51.8%** | Stay out | 46.2% | – | 39 | positive (+0.10) | positive (+0.07) |
| 4 | GOOGL | **51.0%** | Stay out | 49.4% | – | 32 | positive (+0.14) | neutral (-0.01) |
| 5 | AAPL | **47.7%** | Stay out | 51.9% | – | 29 | positive (+0.12) | positive (+0.09) |
| 6 | UNH | **46.1%** | Stay out | 42.8% | – | 24 | positive (+0.11) | positive (+0.08) |
| 7 | AMZN | **45.5%** | Stay out | 62.8% | **Outperform** | 49 | positive (+0.25) | positive (+0.15) |
| 8 | NVDA | **45.3%** | Stay out | 38.2% | – | 83 | neutral (+0.02) | negative (-0.22) |
| 9 | META | **40.1%** | Stay out | 41.2% | – | 46 | positive (+0.13) | neutral (+0.04) |
| 10 | TSLA | **35.5%** | Stay out | 43.7% | – | 25 | positive (+0.09) | positive (+0.07) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 51.0% | 49.2% | 47.7% | 51.9% | 50.2% | 50.1% | 49.7% | 51.0% |
| AMZN | 50.6% | 45.9% | 45.5% | 62.8% | 52.5% | 49.9% | 49.2% | 56.4% |
| GOOGL | 59.5% | 51.2% | 51.0% | 49.4% | 51.0% | 49.0% | 51.1% | 49.2% |
| JPM | 53.3% | 49.1% | 55.1% | 50.6% | 57.0% | 50.1% | 53.1% | 50.4% |
| META | 47.6% | 39.2% | 40.1% | 41.2% | 57.8% | 49.9% | 48.5% | 45.5% |
| MSFT | 59.8% | 52.6% | 51.8% | 46.2% | 56.3% | 50.1% | 54.4% | 48.2% |
| NVDA | 42.9% | 46.0% | 45.3% | 38.2% | 44.0% | 49.8% | 45.0% | 44.0% |
| TSLA | 42.5% | 35.4% | 35.5% | 43.7% | 48.5% | 49.0% | 41.9% | 46.3% |
| UNH | 47.1% | 46.1% | 46.1% | 42.8% | 57.3% | 50.9% | 51.7% | 46.9% |
| XOM | 55.3% | 56.7% | 57.3% | 52.2% | 51.3% | 48.8% | 54.0% | 50.5% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 600 | **50.7%** | 46.7%–54.7% | 45.8% | 51.7% | no | 0.2525 |
| Live, logistic, all sources (VADER) | 600 | **51.7%** | 47.7%–55.7% | 45.8% | 51.7% | no | 0.2545 |
| Live, logistic, all sources (FinBERT) | 600 | **52.5%** | 48.5%–56.5% | 45.8% | 51.7% | no | 0.2537 |
| Live, gradient boosting | 600 | **49.7%** | 45.7%–53.7% | 45.8% | 51.7% | no | 0.2544 |
| Live, ensemble | 600 | **51.2%** | 47.2%–55.2% | 45.8% | 51.7% | no | 0.2515 |
| Historical replay, logistic, price only | 10,368 | **50.9%** | 50.0%–51.9% | 52.2% | 49.7% | no | 0.2524 |
| Historical replay, logistic, all sources (VADER) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, gradient boosting | 9,778 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,778 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 600 | **54.7%** | 50.7%–58.7% | 45.8% | 47.8% | within noise | 0.2518 |
| Live, gradient boosting | 600 | **51.7%** | 47.7%–55.7% | 45.8% | 47.8% | no | 0.2492 |
| Live, ensemble | 600 | **54.5%** | 50.5%–58.5% | 45.8% | 47.8% | within noise | 0.2483 |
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
| under 40% | 45.7% (n=35) | 45.2% (n=93) | 45.7% (n=94) | 44.4% (n=9) | 39.1% (n=23) |
| 40–45% | 49.3% (n=75) | 42.6% (n=94) | 39.4% (n=94) | 35.3% (n=68) | 37.0% (n=81) |
| 45–48% | 41.3% (n=92) | 44.8% (n=67) | 48.6% (n=74) | 54.1% (n=85) | 48.4% (n=95) |
| 48–50% | 43.3% (n=67) | 45.3% (n=53) | 41.7% (n=60) | 44.8% (n=87) | 48.2% (n=83) |
| 50–52% | 50.7% (n=75) | 46.9% (n=49) | 52.8% (n=36) | 49.0% (n=100) | 43.7% (n=87) |
| 52–55% | 42.4% (n=132) | 38.3% (n=81) | 44.7% (n=76) | 45.7% (n=116) | 52.2% (n=113) |
| 55–60% | 50.6% (n=89) | 52.1% (n=94) | 45.7% (n=94) | 45.6% (n=90) | 46.7% (n=90) |
| 60% or more | 45.7% (n=35) | 52.2% (n=69) | 52.8% (n=72) | 42.2% (n=45) | 39.3% (n=28) |
| **Average gap** | **7.4 pts** | **7.0 pts** | **7.8 pts** | **7.7 pts** | **5.2 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 42.1% (n=95) | – | 44.4% (n=18) |
| 40–45% | 39.1% (n=110) | 0.0% (n=1) | 40.0% (n=85) |
| 45–48% | 44.6% (n=65) | 34.0% (n=47) | 40.9% (n=132) |
| 48–50% | 43.4% (n=53) | 46.1% (n=245) | 45.5% (n=99) |
| 50–52% | 50.9% (n=53) | 47.6% (n=296) | 48.9% (n=90) |
| 52–55% | 53.5% (n=71) | 45.5% (n=11) | 49.0% (n=96) |
| 55–60% | 42.7% (n=75) | – | 55.3% (n=76) |
| 60% or more | 55.1% (n=78) | – | 25.0% (n=4) |
| **Average gap** | **5.6 pts** | **4.0 pts** | **4.0 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 496 | 47.4% | -0.3% | -0.9% | -0.042 |
| FinBERT | 400 | 50.0% | -0.2% | -0.2% | +0.007 |

The two scorers agree on the direction of the mood on 62% of 610 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 60 | 41.7% | 50.0% | 50.0% | 45.0% | 48.3% | 53.3% |
| AMZN | 60 | 51.7% | 51.7% | 56.7% | 40.0% | 48.3% | 50.0% |
| GOOGL | 60 | 60.0% | 60.0% | 58.3% | 53.3% | 68.3% | 38.3% |
| JPM | 60 | 46.7% | 46.7% | 53.3% | 36.7% | 38.3% | 40.0% |
| META | 60 | 50.0% | 56.7% | 55.0% | 56.7% | 53.3% | 45.0% |
| MSFT | 60 | 41.7% | 50.0% | 50.0% | 56.7% | 45.0% | 43.3% |
| NVDA | 60 | 55.0% | 56.7% | 56.7% | 55.0% | 56.7% | 33.3% |
| TSLA | 60 | 53.3% | 55.0% | 55.0% | 45.0% | 53.3% | 53.3% |
| UNH | 60 | 53.3% | 40.0% | 38.3% | 53.3% | 45.0% | 46.7% |
| XOM | 60 | 53.3% | 50.0% | 51.7% | 55.0% | 55.0% | 55.0% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 60 | 55.0% | 46.7% | 58.3% | 60.0% |
| AMZN | 60 | 55.0% | 53.3% | 55.0% | 51.7% |
| GOOGL | 60 | 55.0% | 55.0% | 53.3% | 40.0% |
| JPM | 60 | 45.0% | 50.0% | 43.3% | 41.7% |
| META | 60 | 55.0% | 45.0% | 51.7% | 36.7% |
| MSFT | 60 | 55.0% | 46.7% | 55.0% | 41.7% |
| NVDA | 60 | 53.3% | 46.7% | 53.3% | 35.0% |
| TSLA | 60 | 53.3% | 61.7% | 55.0% | 53.3% |
| UNH | 60 | 58.3% | 58.3% | 58.3% | 43.3% |
| XOM | 60 | 61.7% | 53.3% | 61.7% | 55.0% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,097 | +20.2% | +4.3% | 0.31 | 50.1% |
| Top 3 by logistic, all sources (VADER) | 1,097 | +14.7% | +3.2% | 0.26 | 49.9% |
| Top 3 by logistic, all sources (FinBERT) | 1,097 | +17.4% | +3.8% | 0.29 | 49.9% |
| Top 3 by gradient boosting | 1,038 | +43.0% | +9.1% | 0.54 | 36.6% |
| Top 3 by ensemble | 1,038 | +1.5% | +0.4% | 0.11 | 45.6% |
| Buy every stock, every session | 1,097 | -18.3% | -4.5% | -0.17 | 51.8% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,097 | -29.6% | -7.8% | -0.49 | 46.8% |
| Top 3 by gradient boosting | 1,038 | -42.7% | -12.6% | -0.79 | 38.1% |
| Top 3 by ensemble | 1,038 | -18.1% | -4.7% | -0.23 | 46.1% |
| Every stock minus SPY | 1,097 | -58.8% | -18.4% | -2.65 | 41.7% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7835 |  |
| earnings | 10 | 0 | 400 |  |
| finbert | 10 | 0 | 169 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 1001 |  |
| macro_yahoo | 1 | 0 | 1088 |  |
| major_news | 10 | 0 | 999 |  |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11935 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 187 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-21 | 0 | 0 | 31 |
| MSFT | ok | 2026-12-21 | 0 | 0 | 41 |
| NVDA | ok | 2026-12-21 | 0 | 0 | 89 |
| AMZN | ok | 2026-12-21 | 0 | 0 | 51 |
| GOOGL | ok | 2026-12-21 | 0 | 0 | 33 |
| META | ok | 2026-12-21 | 0 | 0 | 47 |
| TSLA | ok | 2026-12-21 | 0 | 0 | 33 |
| JPM | ok | 2026-12-21 | 0 | 0 | 26 |
| XOM | ok | 2026-12-21 | 0 | 0 | 24 |
| UNH | ok | 2026-12-21 | 0 | 0 | 24 |

---

Educational project. Not financial advice.

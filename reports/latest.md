# Stock prediction lab: latest report

Generated 2026-12-31 02:41 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | JPM | **53.6%** | **Buy at open** | 56.3% | **Outperform** | 25 | neutral (-0.04) | positive (+0.11) |
| 2 | NVDA | **51.5%** | Stay out | 53.7% | **Outperform** | 84 | neutral (+0.03) | neutral (-0.03) |
| 3 | UNH | **49.4%** | Stay out | 43.8% | – | 11 | positive (+0.12) | negative (-0.31) |
| 4 | MSFT | **48.8%** | Stay out | 42.7% | – | 43 | neutral (+0.02) | neutral (-0.01) |
| 5 | AMZN | **47.7%** | Stay out | 52.7% | – | 51 | positive (+0.16) | positive (+0.17) |
| 6 | XOM | **47.4%** | Stay out | 55.1% | **Outperform** | 22 | positive (+0.28) | neutral (+0.02) |
| 7 | GOOGL | **46.9%** | Stay out | 46.8% | – | 48 | positive (+0.09) | negative (-0.05) |
| 8 | META | **46.8%** | Stay out | 45.8% | – | 36 | neutral (+0.04) | negative (-0.20) |
| 9 | AAPL | **46.3%** | Stay out | 51.7% | – | 35 | positive (+0.08) | neutral (-0.03) |
| 10 | TSLA | **44.7%** | Stay out | 49.1% | – | 33 | negative (-0.08) | negative (-0.33) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 49.5% | 45.0% | 46.0% | 51.7% | 47.5% | 50.3% | 46.3% | 51.0% |
| AMZN | 48.0% | 47.8% | 46.4% | 52.7% | 47.6% | 50.1% | 47.7% | 51.4% |
| GOOGL | 49.1% | 43.3% | 41.2% | 46.8% | 50.4% | 50.3% | 46.9% | 48.5% |
| JPM | 53.1% | 56.8% | 58.4% | 56.3% | 50.4% | 50.3% | 53.6% | 53.3% |
| META | 43.5% | 42.7% | 41.0% | 45.8% | 50.9% | 50.1% | 46.8% | 47.9% |
| MSFT | 50.6% | 47.6% | 46.9% | 42.7% | 49.9% | 50.3% | 48.8% | 46.5% |
| NVDA | 53.1% | 51.9% | 52.4% | 53.7% | 51.1% | 50.3% | 51.5% | 52.0% |
| TSLA | 48.8% | 41.2% | 45.5% | 49.1% | 48.1% | 50.1% | 44.7% | 49.6% |
| UNH | 48.8% | 48.6% | 48.7% | 43.8% | 50.1% | 50.3% | 49.4% | 47.0% |
| XOM | 49.7% | 45.7% | 48.1% | 55.1% | 49.1% | 49.8% | 47.4% | 52.5% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 650 | **51.1%** | 47.2%–54.9% | 46.3% | 52.2% | no | 0.2518 |
| Live, logistic, all sources (VADER) | 650 | **51.7%** | 47.9%–55.5% | 46.3% | 52.2% | no | 0.2535 |
| Live, logistic, all sources (FinBERT) | 650 | **52.6%** | 48.8%–56.5% | 46.3% | 52.2% | no | 0.2526 |
| Live, gradient boosting | 650 | **50.6%** | 46.8%–54.5% | 46.3% | 52.2% | no | 0.2535 |
| Live, ensemble | 650 | **51.8%** | 48.0%–55.7% | 46.3% | 52.2% | no | 0.2507 |
| Historical replay, logistic, price only | 10,368 | **50.9%** | 50.0%–51.9% | 52.2% | 49.7% | no | 0.2524 |
| Historical replay, logistic, all sources (VADER) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, gradient boosting | 9,778 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,778 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 650 | **54.8%** | 50.9%–58.6% | 45.2% | 48.3% | no | 0.2524 |
| Live, gradient boosting | 650 | **50.8%** | 46.9%–54.6% | 45.2% | 48.3% | no | 0.2492 |
| Live, ensemble | 650 | **54.5%** | 50.6%–58.3% | 45.2% | 48.3% | no | 0.2487 |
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
| under 40% | 45.7% (n=35) | 45.8% (n=96) | 46.4% (n=97) | 44.4% (n=9) | 39.1% (n=23) |
| 40–45% | 50.6% (n=77) | 40.0% (n=100) | 38.0% (n=100) | 36.2% (n=69) | 37.3% (n=83) |
| 45–48% | 40.8% (n=98) | 46.8% (n=77) | 48.8% (n=84) | 52.8% (n=89) | 45.7% (n=105) |
| 48–50% | 42.7% (n=75) | 48.3% (n=60) | 43.8% (n=64) | 44.0% (n=109) | 49.5% (n=95) |
| 50–52% | 49.4% (n=83) | 44.4% (n=54) | 50.0% (n=42) | 49.5% (n=111) | 44.3% (n=97) |
| 52–55% | 43.0% (n=142) | 39.5% (n=86) | 44.0% (n=84) | 46.7% (n=122) | 52.8% (n=123) |
| 55–60% | 52.5% (n=101) | 52.4% (n=105) | 48.5% (n=103) | 47.9% (n=96) | 49.0% (n=96) |
| 60% or more | 48.7% (n=39) | 54.2% (n=72) | 53.9% (n=76) | 42.2% (n=45) | 39.3% (n=28) |
| **Average gap** | **7.2 pts** | **6.6 pts** | **7.3 pts** | **6.8 pts** | **4.3 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 43.0% (n=100) | – | 44.4% (n=18) |
| 40–45% | 39.2% (n=120) | 0.0% (n=3) | 41.1% (n=90) |
| 45–48% | 41.1% (n=73) | 35.3% (n=51) | 40.3% (n=149) |
| 48–50% | 42.6% (n=61) | 46.6% (n=268) | 43.9% (n=107) |
| 50–52% | 50.9% (n=57) | 46.2% (n=316) | 49.5% (n=99) |
| 52–55% | 53.8% (n=78) | 41.7% (n=12) | 47.6% (n=103) |
| 55–60% | 41.8% (n=79) | – | 53.8% (n=80) |
| 60% or more | 53.7% (n=82) | – | 25.0% (n=4) |
| **Average gap** | **6.4 pts** | **4.6 pts** | **4.6 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 535 | 47.9% | -0.2% | -1.0% | -0.032 |
| FinBERT | 436 | 50.9% | -0.2% | -0.2% | +0.014 |

The two scorers agree on the direction of the mood on 60% of 660 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 65 | 40.0% | 52.3% | 52.3% | 47.7% | 50.8% | 50.8% |
| AMZN | 65 | 50.8% | 50.8% | 55.4% | 40.0% | 47.7% | 50.8% |
| GOOGL | 65 | 58.5% | 60.0% | 58.5% | 52.3% | 66.2% | 38.5% |
| JPM | 65 | 49.2% | 47.7% | 55.4% | 40.0% | 41.5% | 43.1% |
| META | 65 | 50.8% | 56.9% | 55.4% | 56.9% | 53.8% | 44.6% |
| MSFT | 65 | 43.1% | 47.7% | 47.7% | 58.5% | 44.6% | 44.6% |
| NVDA | 65 | 53.8% | 55.4% | 55.4% | 52.3% | 55.4% | 35.4% |
| TSLA | 65 | 55.4% | 56.9% | 56.9% | 47.7% | 55.4% | 50.8% |
| UNH | 65 | 53.8% | 38.5% | 36.9% | 55.4% | 46.2% | 47.7% |
| XOM | 65 | 55.4% | 50.8% | 52.3% | 55.4% | 56.9% | 56.9% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 65 | 55.4% | 46.2% | 56.9% | 58.5% |
| AMZN | 65 | 55.4% | 52.3% | 55.4% | 50.8% |
| GOOGL | 65 | 55.4% | 53.8% | 53.8% | 38.5% |
| JPM | 65 | 44.6% | 49.2% | 43.1% | 41.5% |
| META | 65 | 53.8% | 43.1% | 50.8% | 36.9% |
| MSFT | 65 | 56.9% | 46.2% | 56.9% | 40.0% |
| NVDA | 65 | 50.8% | 43.1% | 50.8% | 36.9% |
| TSLA | 65 | 55.4% | 64.6% | 56.9% | 50.8% |
| UNH | 65 | 58.5% | 56.9% | 58.5% | 43.1% |
| XOM | 65 | 61.5% | 52.3% | 61.5% | 55.4% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,102 | +19.8% | +4.2% | 0.30 | 50.2% |
| Top 3 by logistic, all sources (VADER) | 1,102 | +15.3% | +3.3% | 0.26 | 49.9% |
| Top 3 by logistic, all sources (FinBERT) | 1,102 | +17.5% | +3.8% | 0.29 | 49.9% |
| Top 3 by gradient boosting | 1,043 | +44.9% | +9.4% | 0.56 | 36.5% |
| Top 3 by ensemble | 1,043 | +0.8% | +0.2% | 0.11 | 45.6% |
| Buy every stock, every session | 1,102 | -18.5% | -4.6% | -0.17 | 51.8% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,102 | -30.4% | -8.0% | -0.51 | 46.6% |
| Top 3 by gradient boosting | 1,043 | -43.4% | -12.8% | -0.80 | 37.9% |
| Top 3 by ensemble | 1,043 | -19.6% | -5.1% | -0.26 | 46.0% |
| Every stock minus SPY | 1,102 | -59.2% | -18.5% | -2.68 | 41.5% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7762 |  |
| earnings | 10 | 0 | 400 |  |
| finbert | 10 | 0 | 716 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 1005 |  |
| macro_yahoo | 1 | 0 | 1089 |  |
| major_news | 10 | 0 | 1000 |  |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11946 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 191 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-30 | 0 | 8 | 35 |
| MSFT | ok | 2026-12-30 | 0 | 8 | 43 |
| NVDA | ok | 2026-12-30 | 0 | 8 | 84 |
| AMZN | ok | 2026-12-30 | 0 | 8 | 51 |
| GOOGL | ok | 2026-12-30 | 0 | 8 | 48 |
| META | ok | 2026-12-30 | 0 | 8 | 36 |
| TSLA | ok | 2026-12-30 | 0 | 8 | 33 |
| JPM | ok | 2026-12-30 | 0 | 8 | 25 |
| XOM | ok | 2026-12-30 | 0 | 8 | 22 |
| UNH | ok | 2026-12-30 | 0 | 8 | 11 |

---

Educational project. Not financial advice.

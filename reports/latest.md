# Stock prediction lab: latest report

Generated 2026-12-30 02:42 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | NVDA | **57.0%** | **Buy at open** | 57.3% | **Outperform** | 84 | neutral (+0.04) | negative (-0.10) |
| 2 | JPM | **53.9%** | **Buy at open** | 54.1% | **Outperform** | 24 | positive (+0.16) | negative (-0.10) |
| 3 | XOM | **53.5%** | **Buy at open** | 51.6% | – | 21 | positive (+0.22) | positive (+0.15) |
| 4 | AMZN | **51.7%** | Stay out | 49.2% | – | 47 | positive (+0.23) | neutral (-0.05) |
| 5 | UNH | **50.7%** | Stay out | 43.3% | – | 13 | negative (-0.07) | neutral (+0.04) |
| 6 | MSFT | **49.2%** | Stay out | 41.2% | – | 39 | positive (+0.09) | negative (-0.13) |
| 7 | AAPL | **46.2%** | Stay out | 52.4% | **Outperform** | 34 | positive (+0.13) | neutral (-0.01) |
| 8 | META | **43.0%** | Stay out | 45.9% | – | 35 | positive (+0.13) | negative (-0.16) |
| 9 | TSLA | **42.7%** | Stay out | 44.8% | – | 37 | neutral (+0.04) | negative (-0.09) |
| 10 | GOOGL | **37.8%** | Stay out | 45.4% | – | 43 | neutral (+0.02) | negative (-0.30) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 50.6% | 44.4% | 46.2% | 52.4% | 47.1% | 50.2% | 45.8% | 51.3% |
| AMZN | 49.5% | 47.9% | 51.7% | 49.2% | 49.4% | 50.2% | 48.7% | 49.7% |
| GOOGL | 50.4% | 45.1% | 37.8% | 45.4% | 49.9% | 50.2% | 47.5% | 47.8% |
| JPM | 54.8% | 56.8% | 53.9% | 54.1% | 49.4% | 50.2% | 53.1% | 52.2% |
| META | 46.8% | 44.0% | 43.0% | 45.9% | 48.7% | 50.2% | 46.3% | 48.1% |
| MSFT | 52.8% | 48.2% | 49.2% | 41.2% | 50.4% | 50.2% | 49.3% | 45.7% |
| NVDA | 57.3% | 56.8% | 57.0% | 57.3% | 50.7% | 50.2% | 53.8% | 53.8% |
| TSLA | 47.5% | 41.4% | 42.7% | 44.8% | 48.0% | 50.2% | 44.7% | 47.5% |
| UNH | 49.8% | 50.3% | 50.7% | 43.3% | 50.5% | 50.2% | 50.4% | 46.8% |
| XOM | 53.8% | 52.3% | 53.5% | 51.6% | 46.4% | 48.6% | 49.4% | 50.1% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 640 | **51.1%** | 47.2%–55.0% | 46.9% | 52.0% | no | 0.2517 |
| Live, logistic, all sources (VADER) | 640 | **51.7%** | 47.8%–55.6% | 46.9% | 52.0% | no | 0.2536 |
| Live, logistic, all sources (FinBERT) | 640 | **52.8%** | 48.9%–56.7% | 46.9% | 52.0% | no | 0.2528 |
| Live, gradient boosting | 640 | **50.2%** | 46.3%–54.0% | 46.9% | 52.0% | no | 0.2538 |
| Live, ensemble | 640 | **51.7%** | 47.8%–55.6% | 46.9% | 52.0% | no | 0.2508 |
| Historical replay, logistic, price only | 10,368 | **50.9%** | 50.0%–51.9% | 52.2% | 49.7% | no | 0.2524 |
| Historical replay, logistic, all sources (VADER) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, gradient boosting | 9,778 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,778 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 640 | **54.7%** | 50.8%–58.5% | 45.3% | 48.3% | no | 0.2523 |
| Live, gradient boosting | 640 | **51.1%** | 47.2%–55.0% | 45.3% | 48.3% | no | 0.2492 |
| Live, ensemble | 640 | **54.4%** | 50.5%–58.2% | 45.3% | 48.3% | no | 0.2486 |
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
| 40–45% | 50.6% (n=77) | 41.2% (n=97) | 38.8% (n=98) | 36.2% (n=69) | 37.8% (n=82) |
| 45–48% | 41.7% (n=96) | 48.0% (n=75) | 49.4% (n=83) | 54.0% (n=87) | 47.1% (n=102) |
| 48–50% | 43.8% (n=73) | 47.5% (n=59) | 42.9% (n=63) | 46.2% (n=104) | 50.0% (n=92) |
| 50–52% | 50.6% (n=81) | 45.3% (n=53) | 52.5% (n=40) | 50.0% (n=108) | 44.8% (n=96) |
| 52–55% | 43.2% (n=139) | 40.0% (n=85) | 45.1% (n=82) | 46.7% (n=122) | 53.7% (n=121) |
| 55–60% | 53.0% (n=100) | 53.4% (n=103) | 49.0% (n=102) | 47.9% (n=96) | 49.0% (n=96) |
| 60% or more | 48.7% (n=39) | 54.2% (n=72) | 53.9% (n=76) | 42.2% (n=45) | 39.3% (n=28) |
| **Average gap** | **6.7 pts** | **6.4 pts** | **7.2 pts** | **6.6 pts** | **4.1 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 43.0% (n=100) | – | 44.4% (n=18) |
| 40–45% | 38.5% (n=117) | 0.0% (n=3) | 41.1% (n=90) |
| 45–48% | 42.3% (n=71) | 35.3% (n=51) | 40.0% (n=145) |
| 48–50% | 43.3% (n=60) | 46.4% (n=267) | 44.8% (n=105) |
| 50–52% | 50.0% (n=56) | 46.6% (n=307) | 48.5% (n=97) |
| 52–55% | 53.9% (n=76) | 41.7% (n=12) | 48.5% (n=101) |
| 55–60% | 42.3% (n=78) | – | 53.8% (n=80) |
| 60% or more | 53.7% (n=82) | – | 25.0% (n=4) |
| **Average gap** | **6.4 pts** | **4.5 pts** | **4.5 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 528 | 48.1% | -0.2% | -1.0% | -0.030 |
| FinBERT | 429 | 50.6% | -0.2% | -0.2% | +0.005 |

The two scorers agree on the direction of the mood on 61% of 650 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 64 | 40.6% | 51.6% | 51.6% | 46.9% | 50.0% | 51.6% |
| AMZN | 64 | 50.0% | 50.0% | 56.2% | 39.1% | 46.9% | 51.6% |
| GOOGL | 64 | 59.4% | 59.4% | 57.8% | 51.6% | 65.6% | 39.1% |
| JPM | 64 | 50.0% | 48.4% | 56.2% | 39.1% | 42.2% | 43.8% |
| META | 64 | 50.0% | 56.2% | 54.7% | 56.2% | 53.1% | 45.3% |
| MSFT | 64 | 42.2% | 48.4% | 48.4% | 57.8% | 45.3% | 43.8% |
| NVDA | 64 | 54.7% | 56.2% | 56.2% | 53.1% | 56.2% | 35.9% |
| TSLA | 64 | 54.7% | 56.2% | 56.2% | 46.9% | 54.7% | 51.6% |
| UNH | 64 | 53.1% | 39.1% | 37.5% | 56.2% | 46.9% | 48.4% |
| XOM | 64 | 56.2% | 51.6% | 53.1% | 54.7% | 56.2% | 57.8% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 64 | 54.7% | 45.3% | 56.2% | 57.8% |
| AMZN | 64 | 54.7% | 53.1% | 54.7% | 51.6% |
| GOOGL | 64 | 54.7% | 54.7% | 53.1% | 39.1% |
| JPM | 64 | 45.3% | 50.0% | 43.8% | 42.2% |
| META | 64 | 53.1% | 43.8% | 50.0% | 37.5% |
| MSFT | 64 | 57.8% | 45.3% | 57.8% | 39.1% |
| NVDA | 64 | 51.6% | 43.8% | 51.6% | 37.5% |
| TSLA | 64 | 56.2% | 64.1% | 57.8% | 50.0% |
| UNH | 64 | 57.8% | 57.8% | 57.8% | 43.8% |
| XOM | 64 | 60.9% | 53.1% | 60.9% | 54.7% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,101 | +21.5% | +4.6% | 0.32 | 50.2% |
| Top 3 by logistic, all sources (VADER) | 1,101 | +16.9% | +3.6% | 0.28 | 50.0% |
| Top 3 by logistic, all sources (FinBERT) | 1,101 | +19.1% | +4.1% | 0.30 | 50.0% |
| Top 3 by gradient boosting | 1,042 | +42.1% | +8.9% | 0.54 | 36.7% |
| Top 3 by ensemble | 1,042 | +2.7% | +0.7% | 0.13 | 45.7% |
| Buy every stock, every session | 1,101 | -17.7% | -4.4% | -0.16 | 51.9% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,101 | -30.0% | -7.8% | -0.50 | 46.7% |
| Top 3 by gradient boosting | 1,042 | -43.3% | -12.8% | -0.80 | 37.9% |
| Top 3 by ensemble | 1,042 | -18.7% | -4.9% | -0.24 | 46.1% |
| Every stock minus SPY | 1,101 | -59.1% | -18.5% | -2.67 | 41.5% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 0 | 10 | 0 | ValueError: no analyst actions returned |
| earnings | 10 | 0 | 400 |  |
| finbert | 10 | 0 | 658 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 1004 |  |
| macro_yahoo | 1 | 0 | 1089 |  |
| major_news | 9 | 1 | 900 | HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=%28exxonmobil+OR+xom%29+%28site%3Areuters.com+OR+site%3Abloomberg.com+OR+site%3Acnbc.com+OR+site%3Awsj.com+ |
| options | 0 | 10 | 0 | ValueError: no option expiry at least a week out |
| prices | 11 | 0 | 11946 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 190 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-29 | 0 | 8 | 34 |
| MSFT | ok | 2026-12-29 | 0 | 8 | 39 |
| NVDA | ok | 2026-12-29 | 0 | 8 | 84 |
| AMZN | ok | 2026-12-29 | 0 | 8 | 47 |
| GOOGL | ok | 2026-12-29 | 0 | 8 | 43 |
| META | ok | 2026-12-29 | 0 | 8 | 35 |
| TSLA | ok | 2026-12-29 | 0 | 8 | 37 |
| JPM | ok | 2026-12-29 | 0 | 8 | 24 |
| XOM | ok | 2026-12-29 | 0 | 8 | 21 |
| UNH | ok | 2026-12-29 | 0 | 8 | 13 |

---

Educational project. Not financial advice.

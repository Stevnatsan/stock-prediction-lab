# Stock prediction lab: latest report

Generated 2026-12-22 07:32 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | NVDA | **68.9%** | **Buy at open** | 64.9% | **Outperform** | 56 | neutral (+0.01) | neutral (-0.04) |
| 2 | GOOGL | **59.9%** | **Buy at open** | 31.6% | – | 34 | positive (+0.08) | positive (+0.18) |
| 3 | XOM | **57.9%** | **Buy at open** | 55.0% | **Outperform** | 9 | positive (+0.18) | positive (+0.21) |
| 4 | AAPL | **55.1%** | Stay out | 57.2% | **Outperform** | 82 | neutral (+0.03) | neutral (+0.04) |
| 5 | UNH | **52.9%** | Stay out | 39.5% | – | 9 | positive (+0.25) | negative (-0.18) |
| 6 | TSLA | **47.5%** | Stay out | 48.7% | – | 35 | positive (+0.13) | positive (+0.07) |
| 7 | JPM | **47.2%** | Stay out | 45.9% | – | 26 | positive (+0.15) | neutral (-0.03) |
| 8 | MSFT | **44.6%** | Stay out | 40.9% | – | 36 | neutral (+0.01) | negative (-0.09) |
| 9 | AMZN | **43.1%** | Stay out | 51.3% | – | 60 | positive (+0.12) | positive (+0.18) |
| 10 | META | **31.3%** | Stay out | 32.9% | – | 32 | positive (+0.14) | positive (+0.11) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 56.2% | 58.1% | 55.1% | 57.2% | 46.9% | 49.4% | 52.5% | 53.3% |
| AMZN | 46.2% | 49.9% | 43.1% | 51.3% | 48.0% | 49.2% | 49.0% | 50.3% |
| GOOGL | 60.4% | 54.7% | 59.9% | 31.6% | 52.8% | 48.7% | 53.7% | 40.1% |
| JPM | 51.7% | 48.0% | 47.2% | 45.9% | 49.1% | 49.4% | 48.6% | 47.6% |
| META | 41.3% | 30.3% | 31.3% | 32.9% | 50.4% | 48.7% | 40.3% | 40.8% |
| MSFT | 52.9% | 45.6% | 44.6% | 40.9% | 47.9% | 49.2% | 46.7% | 45.1% |
| NVDA | 70.3% | 68.1% | 68.9% | 64.9% | 50.9% | 49.6% | 59.5% | 57.3% |
| TSLA | 53.4% | 47.7% | 47.5% | 48.7% | 50.5% | 49.0% | 49.1% | 48.9% |
| UNH | 49.5% | 53.6% | 52.9% | 39.5% | 53.5% | 49.5% | 53.5% | 44.5% |
| XOM | 53.6% | 57.9% | 57.9% | 55.0% | 48.0% | 49.4% | 53.0% | 52.2% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 590 | **50.7%** | 46.6%–54.7% | 45.6% | 52.0% | no | 0.2526 |
| Live, logistic, all sources (VADER) | 590 | **52.0%** | 48.0%–56.1% | 45.6% | 52.0% | no | 0.2541 |
| Live, logistic, all sources (FinBERT) | 590 | **52.9%** | 48.9%–56.9% | 45.6% | 52.0% | no | 0.2533 |
| Live, gradient boosting | 590 | **49.3%** | 45.3%–53.4% | 45.6% | 52.0% | no | 0.2546 |
| Live, ensemble | 590 | **51.5%** | 47.5%–55.6% | 45.6% | 52.0% | no | 0.2514 |
| Historical replay, logistic, price only | 10,368 | **50.9%** | 50.0%–51.9% | 52.2% | 49.7% | no | 0.2524 |
| Historical replay, logistic, all sources (VADER) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, gradient boosting | 9,778 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,778 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 590 | **54.7%** | 50.7%–58.8% | 45.4% | 48.0% | within noise | 0.2516 |
| Live, gradient boosting | 590 | **52.0%** | 48.0%–56.1% | 45.4% | 48.0% | no | 0.2491 |
| Live, ensemble | 590 | **54.6%** | 50.6%–58.6% | 45.4% | 48.0% | no | 0.2482 |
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
| under 40% | 45.7% (n=35) | 44.6% (n=92) | 45.2% (n=93) | 44.4% (n=9) | 39.1% (n=23) |
| 40–45% | 48.6% (n=74) | 42.6% (n=94) | 39.1% (n=92) | 35.3% (n=68) | 36.2% (n=80) |
| 45–48% | 40.7% (n=91) | 44.6% (n=65) | 47.2% (n=72) | 55.4% (n=83) | 48.9% (n=94) |
| 48–50% | 43.9% (n=66) | 43.1% (n=51) | 41.7% (n=60) | 44.0% (n=84) | 46.2% (n=80) |
| 50–52% | 50.0% (n=74) | 46.9% (n=49) | 52.8% (n=36) | 47.4% (n=97) | 43.7% (n=87) |
| 52–55% | 42.6% (n=129) | 38.0% (n=79) | 45.3% (n=75) | 45.6% (n=114) | 53.2% (n=109) |
| 55–60% | 51.1% (n=88) | 53.3% (n=92) | 46.2% (n=91) | 45.6% (n=90) | 46.1% (n=89) |
| 60% or more | 42.4% (n=33) | 51.5% (n=68) | 52.1% (n=71) | 42.2% (n=45) | 39.3% (n=28) |
| **Average gap** | **7.4 pts** | **7.0 pts** | **7.5 pts** | **8.4 pts** | **5.6 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 41.3% (n=92) | – | 44.4% (n=18) |
| 40–45% | 39.4% (n=109) | 0.0% (n=1) | 39.0% (n=82) |
| 45–48% | 43.8% (n=64) | 34.0% (n=47) | 40.8% (n=130) |
| 48–50% | 42.3% (n=52) | 45.1% (n=235) | 44.9% (n=98) |
| 50–52% | 50.0% (n=52) | 47.6% (n=296) | 48.3% (n=89) |
| 52–55% | 53.5% (n=71) | 45.5% (n=11) | 48.9% (n=94) |
| 55–60% | 42.5% (n=73) | – | 54.7% (n=75) |
| 60% or more | 54.5% (n=77) | – | 25.0% (n=4) |
| **Average gap** | **5.7 pts** | **4.4 pts** | **4.5 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 487 | 47.2% | -0.3% | -0.9% | -0.048 |
| FinBERT | 393 | 50.1% | -0.2% | -0.2% | +0.007 |

The two scorers agree on the direction of the mood on 61% of 600 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 59 | 42.4% | 50.8% | 50.8% | 44.1% | 49.2% | 54.2% |
| AMZN | 59 | 52.5% | 52.5% | 57.6% | 40.7% | 49.2% | 49.2% |
| GOOGL | 59 | 59.3% | 59.3% | 57.6% | 52.5% | 67.8% | 37.3% |
| JPM | 59 | 45.8% | 47.5% | 54.2% | 37.3% | 39.0% | 39.0% |
| META | 59 | 50.8% | 57.6% | 55.9% | 55.9% | 54.2% | 44.1% |
| MSFT | 59 | 42.4% | 49.2% | 49.2% | 55.9% | 44.1% | 44.1% |
| NVDA | 59 | 54.2% | 55.9% | 55.9% | 54.2% | 55.9% | 32.2% |
| TSLA | 59 | 52.5% | 55.9% | 55.9% | 44.1% | 54.2% | 52.5% |
| UNH | 59 | 52.5% | 40.7% | 39.0% | 54.2% | 45.8% | 47.5% |
| XOM | 59 | 54.2% | 50.8% | 52.5% | 54.2% | 55.9% | 55.9% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 59 | 55.9% | 45.8% | 59.3% | 61.0% |
| AMZN | 59 | 54.2% | 54.2% | 54.2% | 50.8% |
| GOOGL | 59 | 55.9% | 55.9% | 54.2% | 39.0% |
| JPM | 59 | 45.8% | 50.8% | 44.1% | 40.7% |
| META | 59 | 55.9% | 45.8% | 52.5% | 35.6% |
| MSFT | 59 | 54.2% | 45.8% | 54.2% | 42.4% |
| NVDA | 59 | 52.5% | 47.5% | 52.5% | 33.9% |
| TSLA | 59 | 54.2% | 62.7% | 55.9% | 52.5% |
| UNH | 59 | 57.6% | 57.6% | 57.6% | 44.1% |
| XOM | 59 | 61.0% | 54.2% | 61.0% | 54.2% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,096 | +20.2% | +4.3% | 0.31 | 50.2% |
| Top 3 by logistic, all sources (VADER) | 1,096 | +15.0% | +3.3% | 0.26 | 49.9% |
| Top 3 by logistic, all sources (FinBERT) | 1,096 | +17.0% | +3.7% | 0.28 | 49.8% |
| Top 3 by gradient boosting | 1,037 | +46.9% | +9.8% | 0.57 | 36.6% |
| Top 3 by ensemble | 1,037 | +1.8% | +0.4% | 0.12 | 45.6% |
| Buy every stock, every session | 1,096 | -18.3% | -4.5% | -0.17 | 51.8% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,096 | -29.4% | -7.7% | -0.48 | 46.8% |
| Top 3 by gradient boosting | 1,037 | -43.1% | -12.8% | -0.80 | 38.1% |
| Top 3 by ensemble | 1,037 | -17.8% | -4.7% | -0.22 | 46.2% |
| Every stock minus SPY | 1,096 | -58.8% | -18.4% | -2.65 | 41.7% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7835 |  |
| earnings | 10 | 0 | 400 |  |
| finbert | 10 | 0 | 139 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 992 |  |
| macro_yahoo | 1 | 0 | 1089 |  |
| major_news | 9 | 1 | 900 | HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=%28unh+OR+unitedhealth%29+%28site%3Areuters.com+OR+site%3Abloomberg.com+OR+site%3Acnbc.com+OR+site%3Awsj.co |
| prices | 11 | 0 | 11946 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| yahoo_rss | 10 | 0 | 187 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-21 | 0 | 0 | 0 |
| MSFT | ok | 2026-12-21 | 0 | 0 | 0 |
| NVDA | ok | 2026-12-21 | 0 | 0 | 0 |
| AMZN | ok | 2026-12-21 | 0 | 0 | 0 |
| GOOGL | ok | 2026-12-21 | 0 | 0 | 0 |
| META | ok | 2026-12-21 | 0 | 0 | 0 |
| TSLA | ok | 2026-12-21 | 0 | 0 | 0 |
| JPM | ok | 2026-12-21 | 0 | 0 | 0 |
| XOM | ok | 2026-12-21 | 0 | 0 | 0 |
| UNH | ok | 2026-12-21 | 0 | 0 | 0 |

---

Educational project. Not financial advice.

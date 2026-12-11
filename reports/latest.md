# Stock prediction lab: latest report

Generated 2026-12-11 11:35 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | TSLA | **60.1%** | **Buy at open** | 66.8% | **Outperform** | 48 | neutral (+0.03) | negative (-0.15) |
| 2 | AMZN | **55.3%** | **Buy at open** | 64.4% | **Outperform** | 49 | positive (+0.14) | neutral (-0.02) |
| 3 | META | **54.9%** | **Buy at open** | 50.9% | – | 46 | positive (+0.10) | negative (-0.05) |
| 4 | AAPL | **54.8%** | Stay out | 63.3% | **Outperform** | 48 | neutral (-0.00) | neutral (+0.01) |
| 5 | XOM | **53.8%** | Stay out | 48.2% | – | 15 | positive (+0.10) | positive (+0.06) |
| 6 | UNH | **53.1%** | Stay out | 44.6% | – | 10 | positive (+0.24) | neutral (-0.03) |
| 7 | JPM | **48.2%** | Stay out | 50.2% | – | 34 | positive (+0.14) | negative (-0.07) |
| 8 | MSFT | **45.9%** | Stay out | 45.5% | – | 50 | positive (+0.07) | negative (-0.16) |
| 9 | NVDA | **40.3%** | Stay out | 39.3% | – | 74 | negative (-0.09) | negative (-0.27) |
| 10 | GOOGL | **28.4%** | Stay out | 34.3% | – | 47 | positive (+0.07) | neutral (-0.04) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 53.8% | 57.6% | 54.8% | 63.3% | 49.2% | 49.6% | 53.4% | 56.4% |
| AMZN | 53.0% | 56.0% | 55.3% | 64.4% | 49.3% | 49.6% | 52.6% | 57.0% |
| GOOGL | 26.9% | 28.2% | 28.4% | 34.3% | 53.0% | 49.6% | 40.6% | 41.9% |
| JPM | 44.6% | 48.1% | 48.2% | 50.2% | 48.5% | 49.6% | 48.3% | 49.9% |
| META | 50.1% | 54.6% | 54.9% | 50.9% | 52.2% | 48.9% | 53.4% | 49.9% |
| MSFT | 45.4% | 46.5% | 45.9% | 45.5% | 51.0% | 49.6% | 48.8% | 47.6% |
| NVDA | 36.2% | 39.7% | 40.3% | 39.3% | 52.4% | 49.6% | 46.1% | 44.4% |
| TSLA | 53.5% | 60.0% | 60.1% | 66.8% | 56.1% | 49.6% | 58.0% | 58.2% |
| UNH | 48.9% | 53.4% | 53.1% | 44.6% | 57.1% | 49.6% | 55.2% | 47.1% |
| XOM | 54.6% | 53.2% | 53.8% | 48.2% | 53.8% | 49.6% | 53.5% | 48.9% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 530 | **50.6%** | 46.3%–54.8% | 44.5% | 51.3% | no | 0.2518 |
| Live, logistic, all sources (VADER) | 530 | **53.0%** | 48.8%–57.3% | 44.5% | 51.3% | no | 0.2528 |
| Live, logistic, all sources (FinBERT) | 530 | **53.6%** | 49.3%–57.8% | 44.5% | 51.3% | no | 0.2522 |
| Live, gradient boosting | 530 | **50.0%** | 45.7%–54.3% | 44.5% | 51.3% | no | 0.2534 |
| Live, ensemble | 530 | **51.7%** | 47.4%–56.0% | 44.5% | 51.3% | no | 0.2501 |
| Historical replay, logistic, price only | 10,358 | **50.9%** | 50.0%–51.9% | 52.2% | 49.8% | no | 0.2523 |
| Historical replay, logistic, all sources (VADER) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, gradient boosting | 9,768 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,768 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 530 | **54.7%** | 50.5%–59.0% | 45.3% | 47.9% | no | 0.2522 |
| Live, gradient boosting | 530 | **53.0%** | 48.8%–57.3% | 45.3% | 47.9% | no | 0.2490 |
| Live, ensemble | 530 | **54.9%** | 50.7%–59.1% | 45.3% | 47.9% | within noise | 0.2485 |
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
| under 40% | 38.5% (n=26) | 41.5% (n=82) | 42.4% (n=85) | 44.4% (n=9) | 33.3% (n=18) |
| 40–45% | 44.9% (n=69) | 44.2% (n=86) | 39.3% (n=84) | 28.1% (n=57) | 33.3% (n=75) |
| 45–48% | 41.8% (n=79) | 40.7% (n=59) | 46.2% (n=65) | 54.5% (n=77) | 47.7% (n=86) |
| 48–50% | 45.0% (n=60) | 39.1% (n=46) | 39.3% (n=56) | 43.1% (n=72) | 47.9% (n=71) |
| 50–52% | 47.1% (n=68) | 46.7% (n=45) | 53.1% (n=32) | 45.7% (n=94) | 41.2% (n=80) |
| 52–55% | 42.4% (n=118) | 38.0% (n=71) | 44.6% (n=65) | 45.5% (n=101) | 52.1% (n=96) |
| 55–60% | 53.1% (n=81) | 54.3% (n=81) | 46.2% (n=80) | 46.1% (n=76) | 46.8% (n=77) |
| 60% or more | 34.5% (n=29) | 50.0% (n=60) | 50.8% (n=63) | 43.2% (n=44) | 40.7% (n=27) |
| **Average gap** | **6.8 pts** | **7.5 pts** | **7.5 pts** | **9.4 pts** | **6.1 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 41.8% (n=79) | – | 50.0% (n=14) |
| 40–45% | 40.6% (n=101) | 0.0% (n=1) | 38.7% (n=75) |
| 45–48% | 41.4% (n=58) | 34.0% (n=47) | 40.7% (n=118) |
| 48–50% | 40.9% (n=44) | 43.8% (n=201) | 42.9% (n=84) |
| 50–52% | 46.8% (n=47) | 48.4% (n=273) | 48.8% (n=84) |
| 52–55% | 55.4% (n=65) | 50.0% (n=8) | 51.2% (n=84) |
| 55–60% | 44.8% (n=67) | – | 52.2% (n=67) |
| 60% or more | 52.2% (n=69) | – | 25.0% (n=4) |
| **Average gap** | **6.5 pts** | **4.5 pts** | **4.9 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 440 | 46.8% | -0.3% | -1.1% | -0.040 |
| FinBERT | 351 | 49.6% | -0.2% | -0.3% | +0.014 |

The two scorers agree on the direction of the mood on 61% of 540 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 53 | 41.5% | 50.9% | 50.9% | 41.5% | 49.1% | 54.7% |
| AMZN | 53 | 50.9% | 54.7% | 56.6% | 39.6% | 45.3% | 45.3% |
| GOOGL | 53 | 60.4% | 60.4% | 58.5% | 52.8% | 69.8% | 35.8% |
| JPM | 53 | 47.2% | 50.9% | 58.5% | 35.8% | 39.6% | 35.8% |
| META | 53 | 49.1% | 56.6% | 54.7% | 58.5% | 54.7% | 43.4% |
| MSFT | 53 | 41.5% | 49.1% | 49.1% | 58.5% | 43.4% | 43.4% |
| NVDA | 53 | 54.7% | 56.6% | 56.6% | 54.7% | 58.5% | 30.2% |
| TSLA | 53 | 50.9% | 52.8% | 52.8% | 47.2% | 50.9% | 50.9% |
| UNH | 53 | 52.8% | 43.4% | 41.5% | 56.6% | 49.1% | 49.1% |
| XOM | 53 | 56.6% | 54.7% | 56.6% | 54.7% | 56.6% | 56.6% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 53 | 60.4% | 47.2% | 64.2% | 62.3% |
| AMZN | 53 | 52.8% | 54.7% | 52.8% | 50.9% |
| GOOGL | 53 | 56.6% | 52.8% | 54.7% | 37.7% |
| JPM | 53 | 45.3% | 56.6% | 45.3% | 39.6% |
| META | 53 | 50.9% | 45.3% | 49.1% | 37.7% |
| MSFT | 53 | 52.8% | 49.1% | 52.8% | 43.4% |
| NVDA | 53 | 56.6% | 50.9% | 56.6% | 32.1% |
| TSLA | 53 | 52.8% | 62.3% | 54.7% | 52.8% |
| UNH | 53 | 60.4% | 56.6% | 60.4% | 41.5% |
| XOM | 53 | 58.5% | 54.7% | 58.5% | 54.7% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,089 | +20.8% | +4.5% | 0.31 | 50.3% |
| Top 3 by logistic, all sources (VADER) | 1,089 | +15.1% | +3.3% | 0.26 | 50.0% |
| Top 3 by logistic, all sources (FinBERT) | 1,089 | +15.7% | +3.4% | 0.27 | 49.9% |
| Top 3 by gradient boosting | 1,030 | +45.8% | +9.7% | 0.57 | 36.7% |
| Top 3 by ensemble | 1,030 | +1.7% | +0.4% | 0.12 | 45.6% |
| Buy every stock, every session | 1,089 | -18.5% | -4.6% | -0.18 | 51.8% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,089 | -28.8% | -7.6% | -0.47 | 46.8% |
| Top 3 by gradient boosting | 1,030 | -42.6% | -12.7% | -0.79 | 38.3% |
| Top 3 by ensemble | 1,030 | -17.8% | -4.7% | -0.23 | 46.2% |
| Every stock minus SPY | 1,089 | -58.3% | -18.3% | -2.63 | 41.7% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7786 |  |
| earnings | 10 | 0 | 500 |  |
| finbert | 10 | 0 | 596 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 1002 |  |
| macro_yahoo | 1 | 0 | 1090 |  |
| major_news | 8 | 2 | 800 | HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=%28unh+OR+unitedhealth%29+%28site%3Areuters.com+OR+site%3Abloomberg.com+OR+site%3Acnbc.com+OR+site%3Awsj.co |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11946 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 298 |  |
| yahoo_rss | 10 | 0 | 179 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-10 | 0 | 8 | 48 |
| MSFT | ok | 2026-12-10 | 0 | 8 | 50 |
| NVDA | ok | 2026-12-10 | 0 | 8 | 74 |
| AMZN | ok | 2026-12-10 | 0 | 8 | 49 |
| GOOGL | ok | 2026-12-10 | 0 | 8 | 47 |
| META | ok | 2026-12-10 | 0 | 8 | 46 |
| TSLA | ok | 2026-12-10 | 0 | 8 | 48 |
| JPM | ok | 2026-12-10 | 0 | 8 | 34 |
| XOM | ok | 2026-12-10 | 0 | 8 | 15 |
| UNH | ok | 2026-12-10 | 0 | 8 | 10 |

---

Educational project. Not financial advice.

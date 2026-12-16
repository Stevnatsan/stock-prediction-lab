# Stock prediction lab: latest report

Generated 2026-12-16 09:51 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | TSLA | **66.3%** | **Buy at open** | 59.3% | **Outperform** | 76 | positive (+0.21) | positive (+0.24) |
| 2 | AMZN | **61.3%** | **Buy at open** | 57.6% | – | 92 | positive (+0.19) | positive (+0.09) |
| 3 | AAPL | **59.8%** | **Buy at open** | 61.1% | **Outperform** | 73 | positive (+0.10) | neutral (+0.01) |
| 4 | NVDA | **59.0%** | Stay out | 55.6% | – | 119 | neutral (+0.03) | negative (-0.25) |
| 5 | JPM | **59.0%** | Stay out | 61.7% | **Outperform** | 46 | neutral (-0.00) | negative (-0.11) |
| 6 | XOM | **54.3%** | Stay out | 53.8% | – | 13 | positive (+0.12) | negative (-0.15) |
| 7 | UNH | **51.0%** | Stay out | 48.7% | – | 21 | positive (+0.12) | positive (+0.15) |
| 8 | META | **47.4%** | Stay out | 48.2% | – | 59 | positive (+0.16) | neutral (-0.03) |
| 9 | MSFT | **42.0%** | Stay out | 41.1% | – | 101 | positive (+0.11) | positive (+0.06) |
| 10 | GOOGL | **41.3%** | Stay out | 52.3% | – | 79 | positive (+0.13) | positive (+0.08) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 55.4% | 59.8% | 59.8% | 61.1% | 57.6% | 49.7% | 58.7% | 55.4% |
| AMZN | 54.3% | 62.4% | 61.3% | 57.6% | 55.2% | 50.0% | 58.8% | 53.8% |
| GOOGL | 35.7% | 38.7% | 41.3% | 52.3% | 55.2% | 50.0% | 46.9% | 51.1% |
| JPM | 45.2% | 59.2% | 59.0% | 61.7% | 52.8% | 49.7% | 56.0% | 55.7% |
| META | 46.4% | 45.4% | 47.4% | 48.2% | 52.6% | 49.7% | 49.0% | 49.0% |
| MSFT | 48.4% | 42.5% | 42.0% | 41.1% | 56.4% | 49.7% | 49.4% | 45.4% |
| NVDA | 46.9% | 59.6% | 59.0% | 55.6% | 54.7% | 50.5% | 57.1% | 53.1% |
| TSLA | 57.7% | 67.4% | 66.3% | 59.3% | 53.9% | 49.7% | 60.7% | 54.5% |
| UNH | 50.4% | 50.3% | 51.0% | 48.7% | 55.2% | 50.0% | 52.8% | 49.3% |
| XOM | 52.1% | 53.7% | 54.3% | 53.8% | 55.5% | 50.0% | 54.6% | 51.9% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 550 | **50.9%** | 46.7%–55.1% | 44.5% | 50.9% | no | 0.2522 |
| Live, logistic, all sources (VADER) | 550 | **52.5%** | 48.4%–56.7% | 44.5% | 50.9% | no | 0.2532 |
| Live, logistic, all sources (FinBERT) | 550 | **53.3%** | 49.1%–57.4% | 44.5% | 50.9% | no | 0.2526 |
| Live, gradient boosting | 550 | **50.9%** | 46.7%–55.1% | 44.5% | 50.9% | no | 0.2530 |
| Live, ensemble | 550 | **51.6%** | 47.5%–55.8% | 44.5% | 50.9% | no | 0.2501 |
| Historical replay, logistic, price only | 10,358 | **50.9%** | 50.0%–51.9% | 52.2% | 49.8% | no | 0.2523 |
| Historical replay, logistic, all sources (VADER) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,358 | **50.4%** | 49.4%–51.3% | 52.2% | 49.8% | no | 0.2544 |
| Historical replay, gradient boosting | 9,768 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,768 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 550 | **54.9%** | 50.8%–59.1% | 45.8% | 47.6% | within noise | 0.2519 |
| Live, gradient boosting | 550 | **52.7%** | 48.6%–56.9% | 45.8% | 47.6% | no | 0.2490 |
| Live, ensemble | 550 | **54.7%** | 50.6%–58.9% | 45.8% | 47.6% | within noise | 0.2483 |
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
| under 40% | 41.4% (n=29) | 42.4% (n=85) | 42.5% (n=87) | 44.4% (n=9) | 31.6% (n=19) |
| 40–45% | 45.7% (n=70) | 43.2% (n=88) | 39.5% (n=86) | 27.6% (n=58) | 33.8% (n=77) |
| 45–48% | 40.5% (n=84) | 41.7% (n=60) | 46.3% (n=67) | 53.8% (n=80) | 47.2% (n=89) |
| 48–50% | 43.5% (n=62) | 40.8% (n=49) | 39.7% (n=58) | 41.2% (n=80) | 48.6% (n=74) |
| 50–52% | 47.8% (n=69) | 45.7% (n=46) | 51.5% (n=33) | 46.9% (n=96) | 41.5% (n=82) |
| 52–55% | 43.2% (n=125) | 37.3% (n=75) | 44.3% (n=70) | 46.7% (n=105) | 52.0% (n=102) |
| 55–60% | 52.4% (n=82) | 54.1% (n=85) | 45.8% (n=83) | 46.2% (n=78) | 46.2% (n=80) |
| 60% or more | 34.5% (n=29) | 50.0% (n=62) | 51.5% (n=66) | 43.2% (n=44) | 40.7% (n=27) |
| **Average gap** | **7.2 pts** | **7.5 pts** | **7.4 pts** | **9.1 pts** | **6.0 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 42.2% (n=83) | – | 46.7% (n=15) |
| 40–45% | 40.2% (n=102) | 0.0% (n=1) | 39.7% (n=78) |
| 45–48% | 43.3% (n=60) | 34.0% (n=47) | 40.8% (n=120) |
| 48–50% | 40.0% (n=45) | 44.8% (n=212) | 44.3% (n=88) |
| 50–52% | 49.0% (n=51) | 48.6% (n=282) | 48.8% (n=86) |
| 52–55% | 55.2% (n=67) | 50.0% (n=8) | 51.2% (n=86) |
| 55–60% | 44.8% (n=67) | – | 53.4% (n=73) |
| 60% or more | 53.3% (n=75) | – | 25.0% (n=4) |
| **Average gap** | **6.1 pts** | **4.0 pts** | **4.2 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 456 | 46.5% | -0.3% | -1.0% | -0.057 |
| FinBERT | 364 | 49.5% | -0.2% | -0.3% | +0.013 |

The two scorers agree on the direction of the mood on 60% of 560 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 55 | 40.0% | 49.1% | 49.1% | 43.6% | 47.3% | 52.7% |
| AMZN | 55 | 52.7% | 54.5% | 58.2% | 40.0% | 47.3% | 47.3% |
| GOOGL | 55 | 60.0% | 60.0% | 58.2% | 54.5% | 69.1% | 36.4% |
| JPM | 55 | 47.3% | 49.1% | 56.4% | 36.4% | 38.2% | 36.4% |
| META | 55 | 50.9% | 58.2% | 56.4% | 60.0% | 56.4% | 43.6% |
| MSFT | 55 | 41.8% | 49.1% | 49.1% | 60.0% | 43.6% | 43.6% |
| NVDA | 55 | 54.5% | 56.4% | 56.4% | 56.4% | 58.2% | 30.9% |
| TSLA | 55 | 52.7% | 54.5% | 54.5% | 47.3% | 52.7% | 52.7% |
| UNH | 55 | 52.7% | 41.8% | 40.0% | 56.4% | 47.3% | 47.3% |
| XOM | 55 | 56.4% | 52.7% | 54.5% | 54.5% | 56.4% | 54.5% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 55 | 58.2% | 47.3% | 61.8% | 60.0% |
| AMZN | 55 | 54.5% | 54.5% | 54.5% | 52.7% |
| GOOGL | 55 | 54.5% | 52.7% | 52.7% | 40.0% |
| JPM | 55 | 45.5% | 54.5% | 43.6% | 40.0% |
| META | 55 | 52.7% | 45.5% | 49.1% | 38.2% |
| MSFT | 55 | 52.7% | 47.3% | 52.7% | 43.6% |
| NVDA | 55 | 54.5% | 49.1% | 54.5% | 32.7% |
| TSLA | 55 | 54.5% | 61.8% | 56.4% | 54.5% |
| UNH | 55 | 61.8% | 58.2% | 61.8% | 41.8% |
| XOM | 55 | 60.0% | 56.4% | 60.0% | 54.5% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,091 | +20.1% | +4.3% | 0.31 | 50.2% |
| Top 3 by logistic, all sources (VADER) | 1,091 | +14.6% | +3.2% | 0.26 | 50.0% |
| Top 3 by logistic, all sources (FinBERT) | 1,091 | +16.6% | +3.6% | 0.28 | 49.9% |
| Top 3 by gradient boosting | 1,032 | +43.8% | +9.3% | 0.55 | 36.5% |
| Top 3 by ensemble | 1,032 | +0.6% | +0.1% | 0.10 | 45.5% |
| Buy every stock, every session | 1,091 | -19.6% | -4.9% | -0.19 | 51.8% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,091 | -28.4% | -7.4% | -0.46 | 46.8% |
| Top 3 by gradient boosting | 1,032 | -42.6% | -12.7% | -0.79 | 38.2% |
| Top 3 by ensemble | 1,032 | -17.3% | -4.5% | -0.22 | 46.2% |
| Every stock minus SPY | 1,091 | -58.4% | -18.3% | -2.64 | 41.7% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 0 | 10 | 0 | ValueError: no analyst actions returned |
| earnings | 10 | 0 | 500 |  |
| finbert | 10 | 0 | 511 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 9 | 1 | 905 | HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=META+stock&hl=en-US&gl=US&ceid=US:en |
| macro_yahoo | 1 | 0 | 1089 |  |
| major_news | 10 | 0 | 900 |  |
| options | 0 | 10 | 0 | ValueError: no option expiry at least a week out |
| prices | 11 | 0 | 11935 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 177 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-14 | 0 | 0 | 73 |
| MSFT | ok | 2026-12-14 | 0 | 0 | 101 |
| NVDA | ok | 2026-12-14 | 0 | 0 | 119 |
| AMZN | ok | 2026-12-14 | 0 | 0 | 92 |
| GOOGL | ok | 2026-12-14 | 0 | 0 | 79 |
| META | ok | 2026-12-14 | 0 | 0 | 59 |
| TSLA | ok | 2026-12-14 | 0 | 0 | 76 |
| JPM | ok | 2026-12-14 | 0 | 0 | 46 |
| XOM | ok | 2026-12-14 | 0 | 0 | 13 |
| UNH | ok | 2026-12-14 | 0 | 0 | 21 |

---

Educational project. Not financial advice.

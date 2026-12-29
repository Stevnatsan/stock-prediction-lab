# Stock prediction lab: latest report

Generated 2026-12-29 04:13 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | JPM | **56.7%** | **Buy at open** | 52.8% | – | 30 | positive (+0.09) | neutral (-0.02) |
| 2 | NVDA | **55.7%** | **Buy at open** | 56.0% | **Outperform** | 67 | negative (-0.06) | negative (-0.12) |
| 3 | XOM | **53.9%** | **Buy at open** | 52.1% | – | 7 | neutral (+0.04) | positive (+0.32) |
| 4 | MSFT | **53.8%** | Stay out | 43.2% | – | 40 | neutral (+0.01) | neutral (-0.02) |
| 5 | AMZN | **52.9%** | Stay out | 56.8% | **Outperform** | 46 | positive (+0.08) | negative (-0.15) |
| 6 | GOOGL | **52.6%** | Stay out | 52.0% | – | 31 | positive (+0.15) | neutral (+0.01) |
| 7 | UNH | **50.1%** | Stay out | 35.5% | – | 21 | positive (+0.22) | positive (+0.40) |
| 8 | META | **49.5%** | Stay out | 53.1% | **Outperform** | 26 | positive (+0.08) | neutral (-0.03) |
| 9 | TSLA | **47.9%** | Stay out | 48.8% | – | 40 | positive (+0.06) | neutral (-0.03) |
| 10 | AAPL | **46.7%** | Stay out | 50.0% | – | 30 | positive (+0.09) | neutral (-0.01) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 50.4% | 43.8% | 44.1% | 50.0% | 49.7% | 50.3% | 46.7% | 50.2% |
| AMZN | 48.9% | 56.9% | 56.3% | 56.8% | 48.9% | 47.4% | 52.9% | 52.1% |
| GOOGL | 53.8% | 56.3% | 53.9% | 52.0% | 48.9% | 50.5% | 52.6% | 51.3% |
| JPM | 55.7% | 60.0% | 58.5% | 52.8% | 53.4% | 51.9% | 56.7% | 52.4% |
| META | 48.0% | 49.2% | 49.0% | 53.1% | 49.7% | 51.1% | 49.5% | 52.1% |
| MSFT | 55.5% | 54.8% | 53.4% | 43.2% | 52.8% | 51.9% | 53.8% | 47.5% |
| NVDA | 57.5% | 59.8% | 60.7% | 56.0% | 51.5% | 52.1% | 55.7% | 54.1% |
| TSLA | 49.6% | 46.7% | 47.5% | 48.8% | 49.2% | 49.1% | 47.9% | 49.0% |
| UNH | 50.3% | 51.0% | 51.6% | 35.5% | 49.2% | 49.9% | 50.1% | 42.7% |
| XOM | 54.7% | 58.1% | 57.2% | 52.1% | 49.7% | 48.7% | 53.9% | 50.4% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 630 | **51.3%** | 47.4%–55.2% | 47.1% | 51.9% | no | 0.2516 |
| Live, logistic, all sources (VADER) | 630 | **51.6%** | 47.7%–55.5% | 47.1% | 51.9% | no | 0.2538 |
| Live, logistic, all sources (FinBERT) | 630 | **52.7%** | 48.8%–56.6% | 47.1% | 51.9% | no | 0.2530 |
| Live, gradient boosting | 630 | **50.0%** | 46.1%–53.9% | 47.1% | 51.9% | no | 0.2538 |
| Live, ensemble | 630 | **51.6%** | 47.7%–55.5% | 47.1% | 51.9% | no | 0.2509 |
| Historical replay, logistic, price only | 10,368 | **50.9%** | 50.0%–51.9% | 52.2% | 49.7% | no | 0.2524 |
| Historical replay, logistic, all sources (VADER) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, gradient boosting | 9,778 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,778 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 630 | **54.4%** | 50.6%–58.3% | 45.6% | 48.3% | no | 0.2526 |
| Live, gradient boosting | 630 | **51.4%** | 47.5%–55.3% | 45.6% | 48.3% | no | 0.2491 |
| Live, ensemble | 630 | **54.3%** | 50.4%–58.2% | 45.6% | 48.3% | no | 0.2487 |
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
| 40–45% | 50.6% (n=77) | 41.7% (n=96) | 39.2% (n=97) | 36.2% (n=69) | 37.8% (n=82) |
| 45–48% | 42.1% (n=95) | 48.6% (n=74) | 50.0% (n=82) | 54.0% (n=87) | 48.0% (n=100) |
| 48–50% | 43.7% (n=71) | 48.3% (n=58) | 43.5% (n=62) | 47.4% (n=97) | 50.5% (n=91) |
| 50–52% | 51.9% (n=79) | 46.2% (n=52) | 53.8% (n=39) | 50.5% (n=107) | 45.3% (n=95) |
| 52–55% | 43.1% (n=137) | 40.5% (n=84) | 46.2% (n=80) | 46.7% (n=120) | 53.8% (n=117) |
| 55–60% | 53.6% (n=97) | 53.1% (n=98) | 47.5% (n=99) | 47.9% (n=96) | 48.9% (n=94) |
| 60% or more | 48.7% (n=39) | 54.2% (n=72) | 54.7% (n=75) | 42.2% (n=45) | 39.3% (n=28) |
| **Average gap** | **6.7 pts** | **6.3 pts** | **7.3 pts** | **6.3 pts** | **4.4 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 43.4% (n=99) | – | 44.4% (n=18) |
| 40–45% | 38.8% (n=116) | 0.0% (n=3) | 41.6% (n=89) |
| 45–48% | 42.3% (n=71) | 34.0% (n=50) | 40.3% (n=144) |
| 48–50% | 44.8% (n=58) | 46.6% (n=264) | 45.2% (n=104) |
| 50–52% | 50.0% (n=56) | 47.0% (n=302) | 48.9% (n=94) |
| 52–55% | 54.2% (n=72) | 45.5% (n=11) | 48.5% (n=97) |
| 55–60% | 42.1% (n=76) | – | 53.8% (n=80) |
| 60% or more | 53.7% (n=82) | – | 25.0% (n=4) |
| **Average gap** | **6.4 pts** | **4.2 pts** | **4.2 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 520 | 48.3% | -0.2% | -0.9% | -0.032 |
| FinBERT | 425 | 50.6% | -0.2% | -0.2% | +0.002 |

The two scorers agree on the direction of the mood on 61% of 640 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 63 | 41.3% | 50.8% | 50.8% | 46.0% | 49.2% | 52.4% |
| AMZN | 63 | 50.8% | 49.2% | 55.6% | 39.7% | 46.0% | 50.8% |
| GOOGL | 63 | 60.3% | 60.3% | 58.7% | 50.8% | 66.7% | 39.7% |
| JPM | 63 | 49.2% | 47.6% | 55.6% | 38.1% | 41.3% | 42.9% |
| META | 63 | 49.2% | 55.6% | 54.0% | 55.6% | 52.4% | 46.0% |
| MSFT | 63 | 42.9% | 49.2% | 49.2% | 58.7% | 46.0% | 44.4% |
| NVDA | 63 | 55.6% | 57.1% | 57.1% | 54.0% | 57.1% | 36.5% |
| TSLA | 63 | 54.0% | 55.6% | 55.6% | 46.0% | 54.0% | 52.4% |
| UNH | 63 | 54.0% | 39.7% | 38.1% | 55.6% | 47.6% | 49.2% |
| XOM | 63 | 55.6% | 50.8% | 52.4% | 55.6% | 55.6% | 57.1% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 63 | 54.0% | 46.0% | 57.1% | 58.7% |
| AMZN | 63 | 54.0% | 54.0% | 54.0% | 50.8% |
| GOOGL | 63 | 55.6% | 55.6% | 54.0% | 39.7% |
| JPM | 63 | 44.4% | 49.2% | 42.9% | 41.3% |
| META | 63 | 54.0% | 44.4% | 50.8% | 38.1% |
| MSFT | 63 | 57.1% | 46.0% | 57.1% | 39.7% |
| NVDA | 63 | 52.4% | 44.4% | 52.4% | 38.1% |
| TSLA | 63 | 55.6% | 63.5% | 57.1% | 50.8% |
| UNH | 63 | 57.1% | 57.1% | 57.1% | 44.4% |
| XOM | 63 | 60.3% | 54.0% | 60.3% | 54.0% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,100 | +22.3% | +4.7% | 0.33 | 50.3% |
| Top 3 by logistic, all sources (VADER) | 1,100 | +17.2% | +3.7% | 0.28 | 50.0% |
| Top 3 by logistic, all sources (FinBERT) | 1,100 | +19.5% | +4.2% | 0.31 | 50.0% |
| Top 3 by gradient boosting | 1,041 | +43.9% | +9.2% | 0.55 | 36.6% |
| Top 3 by ensemble | 1,041 | +3.0% | +0.7% | 0.13 | 45.7% |
| Buy every stock, every session | 1,100 | -17.3% | -4.3% | -0.15 | 51.9% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,100 | -29.7% | -7.8% | -0.49 | 46.7% |
| Top 3 by gradient boosting | 1,041 | -43.1% | -12.7% | -0.80 | 37.9% |
| Top 3 by ensemble | 1,041 | -18.5% | -4.8% | -0.24 | 46.1% |
| Every stock minus SPY | 1,100 | -59.0% | -18.5% | -2.67 | 41.5% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7762 |  |
| earnings | 10 | 0 | 400 |  |
| finbert | 10 | 0 | 840 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 10 | 0 | 1002 |  |
| macro_yahoo | 1 | 0 | 1089 |  |
| major_news | 9 | 1 | 900 | HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=%28exxonmobil+OR+xom%29+%28site%3Areuters.com+OR+site%3Abloomberg.com+OR+site%3Acnbc.com+OR+site%3Awsj.com+ |
| options | 10 | 0 | 20 |  |
| prices | 11 | 0 | 11946 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| stocktwits | 10 | 0 | 300 |  |
| yahoo_rss | 10 | 0 | 192 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-28 | 0 | 8 | 30 |
| MSFT | ok | 2026-12-28 | 0 | 8 | 40 |
| NVDA | ok | 2026-12-28 | 0 | 8 | 67 |
| AMZN | ok | 2026-12-28 | 0 | 8 | 46 |
| GOOGL | ok | 2026-12-28 | 0 | 8 | 31 |
| META | ok | 2026-12-28 | 0 | 8 | 26 |
| TSLA | ok | 2026-12-28 | 0 | 8 | 40 |
| JPM | ok | 2026-12-28 | 0 | 8 | 30 |
| XOM | ok | 2026-12-28 | 0 | 8 | 7 |
| UNH | ok | 2026-12-28 | 0 | 8 | 21 |

---

Educational project. Not financial advice.

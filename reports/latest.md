# Stock prediction lab: latest report

Generated 2027-01-02 07:44 UTC.

## Next-session calls

| Rank | Stock | P(up) | Call | P(beats SPY) | vs the market | Headlines (24 h) | Mood: VADER | Mood: FinBERT |
|---|---|---|---|---|---|---|---|---|
| 1 | JPM | **49.7%** | Stay out | 51.5% | – | 21 | positive (+0.17) | neutral (-0.04) |
| 2 | AAPL | **49.7%** | Stay out | 58.4% | **Outperform** | 28 | negative (-0.06) | negative (-0.08) |
| 3 | AMZN | **48.8%** | Stay out | 52.0% | **Outperform** | 49 | positive (+0.09) | neutral (-0.04) |
| 4 | UNH | **47.9%** | Stay out | 42.7% | – | 3 | neutral (+0.00) | neutral (+0.01) |
| 5 | MSFT | **47.1%** | Stay out | 42.4% | – | 46 | positive (+0.12) | neutral (+0.02) |
| 6 | NVDA | **46.4%** | Stay out | 49.2% | – | 77 | neutral (+0.02) | negative (-0.18) |
| 7 | GOOGL | **46.4%** | Stay out | 51.8% | – | 48 | positive (+0.10) | neutral (-0.01) |
| 8 | XOM | **43.6%** | Stay out | 44.9% | – | 17 | positive (+0.22) | positive (+0.05) |
| 9 | TSLA | **42.9%** | Stay out | 46.1% | – | 36 | positive (+0.06) | negative (-0.10) |
| 10 | META | **42.9%** | Stay out | 40.9% | – | 32 | positive (+0.15) | positive (+0.06) |

Every model's probability:

| Stock | P(up): logistic, price only | P(up): logistic, all sources (VADER) | P(up): logistic, all sources (FinBERT) | P(beats SPY): logistic, all sources (VADER) | P(up): gradient boosting | P(beats SPY): gradient boosting | P(up): ensemble | P(beats SPY): ensemble |
|---|---|---|---|---|---|---|---|---|
| AAPL | 50.4% | 51.1% | 49.2% | 58.4% | 48.3% | 49.8% | 49.7% | 54.1% |
| AMZN | 47.8% | 51.5% | 49.0% | 52.0% | 46.1% | 49.8% | 48.8% | 50.9% |
| GOOGL | 49.1% | 44.7% | 43.9% | 51.8% | 48.1% | 49.8% | 46.4% | 50.8% |
| JPM | 51.5% | 51.6% | 51.6% | 51.5% | 47.9% | 49.8% | 49.7% | 50.7% |
| META | 44.4% | 39.8% | 40.2% | 40.9% | 46.0% | 47.8% | 42.9% | 44.4% |
| MSFT | 50.1% | 46.1% | 45.9% | 42.4% | 48.1% | 49.8% | 47.1% | 46.1% |
| NVDA | 47.8% | 45.7% | 45.5% | 49.2% | 47.2% | 51.0% | 46.4% | 50.1% |
| TSLA | 47.6% | 40.8% | 42.1% | 46.1% | 45.0% | 49.8% | 42.9% | 47.9% |
| UNH | 50.4% | 47.7% | 48.8% | 42.7% | 48.2% | 49.9% | 47.9% | 46.3% |
| XOM | 44.3% | 42.6% | 43.4% | 44.9% | 44.6% | 47.7% | 43.6% | 46.3% |

## Accuracy: up or down?

| | Predictions | Accuracy | 95% range | Always up | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, price only | 660 | **50.8%** | 46.9%–54.6% | 46.2% | 52.1% | no | 0.2518 |
| Live, logistic, all sources (VADER) | 660 | **51.5%** | 47.7%–55.3% | 46.2% | 52.1% | no | 0.2537 |
| Live, logistic, all sources (FinBERT) | 660 | **52.4%** | 48.6%–56.2% | 46.2% | 52.1% | no | 0.2527 |
| Live, gradient boosting | 660 | **50.6%** | 46.8%–54.4% | 46.2% | 52.1% | no | 0.2535 |
| Live, ensemble | 660 | **51.7%** | 47.9%–55.5% | 46.2% | 52.1% | no | 0.2508 |
| Historical replay, logistic, price only | 10,368 | **50.9%** | 50.0%–51.9% | 52.2% | 49.7% | no | 0.2524 |
| Historical replay, logistic, all sources (VADER) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, logistic, all sources (FinBERT) | 10,368 | **50.4%** | 49.4%–51.3% | 52.2% | 49.7% | no | 0.2544 |
| Historical replay, gradient boosting | 9,778 | **50.1%** | 49.1%–51.1% | 52.3% | 49.8% | no | 0.2592 |
| Historical replay, ensemble | 9,778 | **51.5%** | 50.5%–52.5% | 52.3% | 49.8% | no | 0.2533 |

## Accuracy: beats the market?

| | Predictions | Accuracy | 95% range | Always beats | Same as today | Beats baselines? | Brier |
|---|---|---|---|---|---|---|---|
| Live, logistic, all sources (VADER) | 660 | **54.5%** | 50.7%–58.3% | 45.6% | 48.0% | within noise | 0.2524 |
| Live, gradient boosting | 660 | **50.9%** | 47.1%–54.7% | 45.6% | 48.0% | no | 0.2493 |
| Live, ensemble | 660 | **54.2%** | 50.4%–58.0% | 45.6% | 48.0% | no | 0.2487 |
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
| 40–45% | 50.0% (n=78) | 40.8% (n=103) | 38.2% (n=102) | 36.2% (n=69) | 38.1% (n=84) |
| 45–48% | 40.4% (n=99) | 45.7% (n=81) | 47.7% (n=88) | 51.6% (n=91) | 45.5% (n=110) |
| 48–50% | 45.0% (n=80) | 49.2% (n=61) | 45.5% (n=66) | 44.6% (n=112) | 49.5% (n=97) |
| 50–52% | 48.8% (n=84) | 43.6% (n=55) | 50.0% (n=42) | 49.1% (n=116) | 43.9% (n=98) |
| 52–55% | 42.4% (n=144) | 39.5% (n=86) | 43.5% (n=85) | 46.7% (n=122) | 52.4% (n=124) |
| 55–60% | 52.5% (n=101) | 51.9% (n=106) | 48.1% (n=104) | 47.9% (n=96) | 49.0% (n=96) |
| 60% or more | 48.7% (n=39) | 54.2% (n=72) | 53.9% (n=76) | 42.2% (n=45) | 39.3% (n=28) |
| **Average gap** | **7.1 pts** | **6.6 pts** | **7.0 pts** | **6.5 pts** | **4.4 pts** |

**Beats the market?**

| Predicted | Logistic, all sources (VADER) | Gradient boosting | Ensemble |
|---|---|---|---|
| under 40% | 43.0% (n=100) | – | 44.4% (n=18) |
| 40–45% | 39.3% (n=122) | 0.0% (n=3) | 41.1% (n=90) |
| 45–48% | 42.7% (n=75) | 35.3% (n=51) | 40.8% (n=152) |
| 48–50% | 43.5% (n=62) | 46.8% (n=269) | 45.0% (n=109) |
| 50–52% | 50.0% (n=58) | 46.8% (n=325) | 49.5% (n=101) |
| 52–55% | 55.0% (n=80) | 41.7% (n=12) | 48.1% (n=106) |
| 55–60% | 42.0% (n=81) | – | 53.8% (n=80) |
| 60% or more | 53.7% (n=82) | – | 25.0% (n=4) |
| **Average gap** | **6.3 pts** | **4.2 pts** | **4.2 pts** |

![Calibration](calibration.png)

## Headline sentiment: VADER vs FinBERT

Every headline is scored by both. Two ways to compare them: the live accuracy of the two otherwise identical logistic models above (*all sources (VADER)* vs *all sources (FinBERT)*), and directly, below: does the mood predict the next session?

| Scorer | Stock-days with a clear mood | Mood matched the next session | Next-session return: positive mood | negative mood | Rank correlation with return |
|---|---|---|---|---|---|
| VADER | 541 | 47.9% | -0.2% | -0.9% | -0.033 |
| FinBERT | 442 | 50.5% | -0.2% | -0.2% | +0.008 |

The two scorers agree on the direction of the mood on 60% of 670 stock-days with headlines.

## Per stock: up or down?

Based on live predictions.

| Stock | Sessions | Logistic, price only | Logistic, all sources (VADER) | Logistic, all sources (FinBERT) | Gradient boosting | Ensemble | Always up |
|---|---|---|---|---|---|---|---|
| AAPL | 66 | 40.9% | 53.0% | 53.0% | 48.5% | 51.5% | 50.0% |
| AMZN | 66 | 51.5% | 51.5% | 56.1% | 40.9% | 48.5% | 50.0% |
| GOOGL | 66 | 57.6% | 59.1% | 57.6% | 53.0% | 65.2% | 39.4% |
| JPM | 66 | 48.5% | 47.0% | 54.5% | 39.4% | 40.9% | 42.4% |
| META | 66 | 51.5% | 57.6% | 56.1% | 56.1% | 54.5% | 43.9% |
| MSFT | 66 | 42.4% | 48.5% | 48.5% | 59.1% | 45.5% | 43.9% |
| NVDA | 66 | 53.0% | 54.5% | 54.5% | 51.5% | 54.5% | 34.8% |
| TSLA | 66 | 54.5% | 56.1% | 56.1% | 47.0% | 54.5% | 51.5% |
| UNH | 66 | 53.0% | 37.9% | 36.4% | 56.1% | 45.5% | 48.5% |
| XOM | 66 | 54.5% | 50.0% | 51.5% | 54.5% | 56.1% | 57.6% |

## Per stock: beats the market?

Based on live predictions.

| Stock | Sessions | Logistic, all sources (VADER) | Gradient boosting | Ensemble | Always beats |
|---|---|---|---|---|---|
| AAPL | 66 | 54.5% | 45.5% | 56.1% | 57.6% |
| AMZN | 66 | 56.1% | 53.0% | 56.1% | 51.5% |
| GOOGL | 66 | 54.5% | 54.5% | 53.0% | 39.4% |
| JPM | 66 | 43.9% | 48.5% | 42.4% | 40.9% |
| META | 66 | 53.0% | 43.9% | 50.0% | 37.9% |
| MSFT | 66 | 57.6% | 45.5% | 57.6% | 39.4% |
| NVDA | 66 | 51.5% | 43.9% | 51.5% | 37.9% |
| TSLA | 66 | 54.5% | 65.2% | 56.1% | 51.5% |
| UNH | 66 | 57.6% | 57.6% | 57.6% | 43.9% |
| XOM | 66 | 62.1% | 51.5% | 62.1% | 56.1% |

## Paper trading (simulated from prices)

Hypothetical: each session a strategy buys, at the open, the (up to) 3 stocks its model rates highest with P ≥ 52%, and sells them at the close, paying 5 bp per trade. The *beats the market* version also shorts the same amount of SPY, so it only earns the stocks' return above the market's (two trades, double cost).

**Up or down**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, price only | 1,103 | +19.1% | +4.1% | 0.30 | 50.1% |
| Top 3 by logistic, all sources (VADER) | 1,103 | +14.3% | +3.1% | 0.25 | 49.9% |
| Top 3 by logistic, all sources (FinBERT) | 1,103 | +16.7% | +3.6% | 0.28 | 49.9% |
| Top 3 by gradient boosting | 1,044 | +42.1% | +8.9% | 0.54 | 36.6% |
| Top 3 by ensemble | 1,044 | +0.0% | +0.0% | 0.10 | 45.6% |
| Buy every stock, every session | 1,103 | -18.8% | -4.6% | -0.18 | 51.8% |

**Beats the market (market-neutral)**

| Strategy | Sessions | Total return | Per year | Sharpe | Winning days |
|---|---|---|---|---|---|
| Top 3 by logistic, all sources (VADER) | 1,103 | -30.3% | -7.9% | -0.50 | 46.7% |
| Top 3 by gradient boosting | 1,044 | -43.3% | -12.8% | -0.80 | 37.8% |
| Top 3 by ensemble | 1,044 | -19.3% | -5.0% | -0.25 | 46.1% |
| Every stock minus SPY | 1,103 | -59.0% | -18.5% | -2.66 | 41.5% |

![Paper trading](paper_trading.png)

## Paper orders at Alpaca (real fills)

No paper orders yet. Connect an Alpaca paper account (see the README) and the champion's picks are sent as real simulated orders every session.

## Data sources this run

| Source | Calls ok | Failed | Items | Note |
|---|---|---|---|---|
| alpaca | 0 | 0 | 0 | skipped: set ALPACA_API_KEY and ALPACA_SECRET_KEY to enable |
| analysts | 10 | 0 | 7752 |  |
| earnings | 10 | 0 | 400 |  |
| finbert | 10 | 0 | 136 |  |
| finnhub | 0 | 0 | 0 | skipped: set FINNHUB_API_KEY to enable |
| fred | 0 | 1 | 0 | ReadTimeout: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) |
| google_news | 9 | 1 | 900 | HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=UNH+stock&hl=en-US&gl=US&ceid=US:en |
| macro_yahoo | 1 | 0 | 1088 |  |
| major_news | 10 | 0 | 1000 |  |
| prices | 11 | 0 | 11935 |  |
| reddit | 0 | 0 | 0 | skipped: set REDDIT_CLIENT_ID and REDDIT_CLIENT_SECRET to enable |
| sec_filings | 0 | 0 | 0 | skipped: set SEC_USER_AGENT to enable |
| yahoo_rss | 10 | 0 | 192 |  |

## This run, per stock

| Stock | Status | Data through | History replayed | Scored today | Headlines (24 h) |
|---|---|---|---|---|---|
| AAPL | ok | 2026-12-31 | 0 | 0 | 0 |
| MSFT | ok | 2026-12-31 | 0 | 0 | 0 |
| NVDA | ok | 2026-12-31 | 0 | 0 | 0 |
| AMZN | ok | 2026-12-31 | 0 | 0 | 0 |
| GOOGL | ok | 2026-12-31 | 0 | 0 | 0 |
| META | ok | 2026-12-31 | 0 | 0 | 0 |
| TSLA | ok | 2026-12-31 | 0 | 0 | 0 |
| JPM | ok | 2026-12-31 | 0 | 0 | 0 |
| XOM | ok | 2026-12-31 | 0 | 0 | 0 |
| UNH | ok | 2026-12-31 | 0 | 0 | 0 |

---

Educational project. Not financial advice.

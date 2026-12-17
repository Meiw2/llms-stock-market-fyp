# LLMs and the Stock Market (DSC4116 Final Year Project)

**Course:** DSC4116 Data Science Final Year Project  
**Supervisor:** Prof. Xiao QIAO  
**Period Covered:** `2026-01-01` to `2026-12-17`

## Overview
This repository contains the data collection, trading-day alignment, headline sentiment scoring, and baseline strategy backtesting pipeline for ten technology and semiconductor stocks: `NVDA`, `AAPL`, `MSFT`, `GOOGL`, `AMZN`, `META`, `TSLA`, `AMD`, `AVGO`, and `MU`.

Each news headline is shifted to the first valid trading session on or after its publication date (`aligned_trade_date >= pub_date`) to avoid look-ahead bias, scored with `distilbert-base-uncased-finetuned-sst-2-english` (`+1` positive / `-1` negative), aggregated by trading day, and evaluated on next-day returns (`252` trading days annualized, zero transaction costs in this baseline run).

## Repository Contents
* Notebook with the 10-stock batch pipeline and verified output
* `multi10_stock_summary.csv`: Per-stock evaluation metrics and backtest summary across all 10 tickers
* `multi10_daily_backtest.csv`: Daily aligned sentiment scores, signals, and strategy returns (`2,018` stock-day observations across `11,052` aligned news headlines)
* `README.md`: Project documentation

## Latest 10-Stock Summary (`2026-01-01` to `2026-12-17`)
* **Total Aligned Headlines:** `11,052` (mean `1,105.2` per stock)
* **Total Evaluated Stock-Days:** `2,018` (mean `201.8` days per stock)
* **Average Next-Day Direction Accuracy:** `50.93%` (mean Precision `54.38%`, Recall `11.37%`, F1 `18.11%`)
* **Average Buy & Hold Cumulative Return:** `+33.17%`
* **Average Long-Only Cumulative Return:** `+4.31%`
* **Average Long-Short Cumulative Return:** `-14.92%` (mean Sharpe `-0.36`, mean MDD `41.91%`)

## AI / LLM Disclosure
* **Sentiment Model:** `distilbert-base-uncased-finetuned-sst-2-english` via Hugging Face `transformers` is used within the pipeline to generate daily sentiment polarity signals.
* **Generative AI Assistance:** Generative AI tools were used to assist with code structuring, debugging, and documentation drafting; all data alignment, metrics, and results were verified by the author.

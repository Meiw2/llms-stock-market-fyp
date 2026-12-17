# LLMs and the Stock Market (DSC4116 Final Year Project)

## Overview
Automated pipeline for collecting historical stock prices and news headlines, aligning publication dates to the next valid trading day to avoid look-ahead bias, scoring daily sentiment with a pretrained Transformer model (`distilbert-base-uncased-finetuned-sst-2-english`), and backtesting next-day direction prediction alongside simple trading strategies (`Buy & Hold`, `Long-Only`, and `Long-Short`) across 10 technology and semiconductor stocks (`NVDA`, `AAPL`, `MSFT`, `GOOGL`, `AMZN`, `META`, `TSLA`, `AMD`, `AVGO`, `MU`).

## Files
- `Finalyearproject (6).ipynb`: Colab notebook containing the 10-stock batch pipeline and earlier prototype cells.
- `multi10_stock_summary.csv`: 10-stock summary metrics and strategy performance table.
- `multi10_daily_backtest.csv`: Daily sentiment scores, signals, and strategy return series across all 10 stocks.
- `README.md`: Project summary and AI/model usage disclosure.

## AI and Model Usage Disclosure
- **Sentiment model:** `distilbert-base-uncased-finetuned-sst-2-english` (Hugging Face `transformers`) is used to score news headlines for daily sentiment aggregation and backtest signals.
- **Development and writing support:** AI tools were used to assist with code structuring, debugging, and text organization; all code logic, data alignment, metrics, and final claims were verified by the author.

## Future Work
Planned extensions include testing financial-domain sentiment models (such as FinBERT), adding signal thresholds, evaluating market-neutral portfolios, and incorporating transaction costs.

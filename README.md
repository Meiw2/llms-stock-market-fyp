# llms-stock-market-fyp
# LLMs and the Stock Market (DSC4116 Final Year Project — Interim Submission)

This repository contains the code and verified preliminary outputs for the Final Year Project (FYP) **LLMs and the Stock Market** (Interim Report submission, December 2026).

## 1. Project Overview
We build an automated pipeline to collect historical equity prices and financial news headlines, align news publication dates to the next valid trading day (preventing look-ahead bias), score daily sentiment using a pretrained Transformer sentiment model (`distilbert-base-uncased-finetuned-sst-2-english`), and evaluate next-day direction prediction and simple trading strategies (`Buy & Hold`, `LLM Long-Only`, and `LLM Long-Short`).

## 2. Verified Preliminary Scope (10 Stocks, Jan–Dec 2026)
- **Tickers (10):** `NVDA`, `AAPL`, `MSFT`, `GOOGL`, `AMZN`, `META`, `TSLA`, `AMD`, `AVGO`, `MU`
- **Sample Period:** `2026-01-01` to `2026-12-17`
- **Verified Dataset Size:** 11,156 aligned news headlines across 2,034 stock-day evaluation observations (average 1,115.6 news items and 203.4 evaluation days per stock)
- **Key Preliminary Findings:**
  - Average next-day direction accuracy across the 10 stocks is **50.49%** (average precision **50.20%**, recall **10.47%**, F1-score **16.61%**).
  - Average cumulative returns are **+25.90%** for `Buy & Hold`, **+1.60%** for `LLM Long-Only`, and **-17.16%** (average Sharpe **-0.35**) for `LLM Long-Short`.
  - The general-domain SST-2 model exhibits a strong negative classification bias on financial headlines (low recall on up days), benefiting `LLM Long-Short` on weaker/range-bound names (`META` +22.77%, `NVDA` +9.37%, `MSFT` +9.33%, `GOOGL` +7.23%) while causing heavy short-side drawdowns on strongly rallying names (`MU` -87.82%, `AMD` -62.28%).

## 3. Repository Files
- `Finalyearproject (6).ipynb`: Google Colab notebook containing the multi-stock batch pipeline (`NVDA` through `MU`) and earlier prototype/testing cells.
- `multi10_stock_summary.csv`: Verified 10-stock summary metrics and strategy performance table.
- `multi10_daily_backtest.csv`: Verified daily sentiment scores, trading signals, and strategy return series across all 10 stocks (2,034 rows).
- `README.md`: Project documentation and LLM usage disclosure.

## 4. LLM and AI Assistance Disclosure
- **Sentiment Model in Pipeline:** `distilbert-base-uncased-finetuned-sst-2-english` (via Hugging Face `transformers`) is used to classify news headlines into positive/negative sentiment scores for daily aggregation and strategy signal generation.
- **Development & Writing Assistance:** AI tools were used as coding and drafting assistants during pipeline structuring, debugging, and report organization. All code logic, data alignment rules, statistical metrics, and report claims were verified and reviewed by the author.

## 5. Planned Next Steps (Semester B)
- Extend the historical sample window and evaluate domain-specific financial sentiment models (e.g., FinBERT) alongside confidence/neutral thresholds.
- Test cross-sectional market-neutral portfolios and incorporate transaction cost assumptions.

# FinFlow 360 / Financial Intelligence Platform

A full-stack financial data platform I built in under 5 weeks using Python, MySQL, and Power BI. It pulls live market data every evening, runs 3 machine learning models, updates 5 dashboards automatically, and sends email alerts when signals fire. No manual steps. No CSV files.


## What it does

I built this project to prove I could take a financial data problem from raw API data all the way to a live dashboard and automated alerts, without any manual intervention in between.

The system tracks 7 assets (AAPL, MSFT, AMZN, NVDA, META, BTC-USD, SPY), processes 21,197 rows of real market data going back to 2015, and runs every evening automatically.

## How it works

Raw market data comes in from Yahoo Finance. Python cleans it and loads it into a MySQL database. Three ML models then run on that data and write their predictions back to the same database. Power BI reads everything live. Excel reports get generated per client and emailed out. If anything interesting happens, the alert engine fires an email.

Everything talks to everything. One database. Zero duplication.

## The 6 modules

**Module 1 : MySQL Data Warehouse**

The backbone of the whole system. A star schema with 15 tables, 6 stored procedures that calculate portfolio NAV, P&L, Sharpe ratio and drawdown, and 6 views that Power BI reads directly. No CSV exports, no intermediate files.

**Module 2 : Python ETL Pipeline (etl_pipeline.py)**

Downloads fresh OHLCV data for all 7 assets from Yahoo Finance every evening. Uses delta detection so it only pulls what is new. Loads everything into MySQL in about 30 seconds. Logs every run to an audit table.

**Module 3 : ML Engine (ml_engine.py)**

Three models running on the same data:
- Trading signal engine: BUY/SELL/HOLD per asset using RSI, MA crossover, and 20-day momentum
- Client risk scoring: XGBoost classifier assigning Low/Medium/High risk tier per client
- Anomaly detection: IsolationForest flagging unusual transactions

All predictions write back to SQL and show up in Power BI instantly.

**Module 4 : Power BI Dashboards**

Five dashboards all connected to MySQL via DirectQuery. They update the moment new data lands. No scheduled refresh, no manual export.

- Trading Signals: live BUY/SELL/HOLD with RSI bars and confidence scores
- Client Risk: risk tier distribution and individual client scores
- Market Intelligence: price history and volume across all assets
- Portfolio Performance: NAV, P&L, and returns by client
- Price Analysis: full OHLCV with date and ticker filters

**Module 5 : Excel Reports (excel_report.py)**

Generates a formatted multi-sheet Excel report for each client every month. Executive summary, market signals, risk metrics, color-coded BUY/SELL/HOLD. Gets emailed automatically. Zero manual formatting.

**Module 6 : Alert Engine (alert_engine.py)**

Checks 8 conditions every evening. Sends an HTML email when something important happens: a BUY signal, RSI crossing 70 or 30, a VaR breach, or a client risk tier change. Everything gets logged to SQL for the audit trail.


## First production run results

21,197 rows loaded in 32 seconds
7 trading signals generated (1 BUY on AAPL, 6 SELL)
5 clients risk-scored by XGBoost
7 live alerts fired and logged
5 Excel reports auto-generated and emailed


![FinFlow 360 Live Alert Email](alert_email.png)

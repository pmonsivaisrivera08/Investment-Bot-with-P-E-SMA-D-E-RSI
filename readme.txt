🤖 Value and Momentum Trading Bot (pe_bot.py)
📄 Overview
This Python script is an advanced trading analysis and simulation tool designed to evaluate stocks using a robust set of fundamental and technical metrics.
The bot combines value investing criteria (based on P/E, P/B, and Debt/Equity) with momentum and overbought/oversold analysis (using 200 SMA and RSI) to generate clear trading signals (STRONG_BUY, BUY, HOLD, SELL, STRONG_SELL).
It is ideal for automating the stock filtering process and simulating investment strategies before committing real capital.
✨ Key Features
* Multifactorial Analysis: Evaluates stocks based on:
   * P/E (Price-to-Earnings): Main buy/sell criterion.
   * P/B (Price-to-Book): Additional filter for value buys.
   * D/E (Debt-to-Equity): Financial health metric.
   * 200 SMA (200-Day Simple Moving Average): To confirm long-term momentum.
   * RSI (Relative Strength Index): To detect overbought or oversold conditions.
* Portfolio Simulation: Includes a Portfolio class to simulate trades, calculate remaining cash, and apply commission rates.
* Execution Modes: Supports single run (--once) or continuous loop (--loop) with definable intervals.
* Data Source: Uses the yfinance library to fetch up-to-date financial and pricing data.
🛠️ Installation
Make sure you have Python 3.x installed. Then, install the necessary dependencies:
pip install pandas yfinance requests python-dotenv tqdm


🚀 Usage
The bot can be run in Command Line Interface (CLI) mode or in Interactive mode (if run without arguments).
1. Interactive Mode
Simply execute the script and follow the prompts:
python pe_bot.py


2. CLI Mode (Full Example)
Execute a single portfolio simulation run for value tickers, setting a higher P/E buy threshold and a 0.1% commission:
python pe_bot.py \
   --once \
   --simulate \
   --simulate-cash 50000 \
   --tickers WMT,JPM,XOM,CVX \
   --buy-threshold 18.0 \
   --commission-rate 0.001 \
   --sma-required


⚙️ Key Configuration Parameters
You can adjust these values via CLI arguments or by editing environment variables:
Parameter
	CLI Argument
	Default Value
	Description
	Tickers
	--tickers
	AAPL,MSFT,AMZN,GOOGL
	Comma-separated list of symbols.
	Buy Threshold (P/E)
	--buy-threshold
	12.0
	Generates BUY if P/E < X.
	Sell Threshold (P/E)
	--sell-threshold
	25.0
	Generates SELL if P/E > X.
	P/B Threshold
	--pb-threshold
	3.0
	Confirms STRONG_BUY if P/B < X.
	Require 200 SMA
	--sma-required
	False
	Requires Price > 200 SMA for STRONG_BUY.
	Commission Rate
	--commission-rate
	0.0
	Commission per trade (e.g., 0.001 is 0.1%).
	Loop Mode
	--loop
	False
	Continuous execution.
	Interval (minutes)
	--interval
	60
	Wait time between executions in loop mode.
	🔒 Ownership and License
Author: pmonsivaisrivera08
License:
This software is completely proprietary. It is not distributed under any open-source license. All rights reserved to the author.
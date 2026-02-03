# Quantitative-Risk-Management-Bot

## Project Description
This project is an algorithmic trading strategy developed in Pine Script that implements a trend-following logic using RSI momentum indicators and a dynamic risk management mechanism based on Average True Range (ATR). The primary objective is to automate the entry and exit process, eliminating emotional decision-making by relying strictly on quantitative data to capture major market trends.

## The Math
The core of this system is its dynamic exit strategy, which adapts to market noise rather than using arbitrary fixed percentages.

The trailing stop level is calculated using the following formula:

$$Stop Level = Highest High - (ATR_{period} \times Multiplier)$$

**Why ATR?**
Unlike fixed percentage stops (e.g., 10%), using ATR (Average True Range) allows the algorithm to normalize risk based on the asset's current volatility (standard deviation). This prevents premature stop-outs during normal market "noise" while tightening the exit trigger as the trend accelerates.

## Features
* **Trend Filter (MA200):** A regime filter that strictly prohibits long positions unless the asset is trading above its 200-day Simple Moving Average, ensuring trades are only taken in macro-uptrends.
* **Volatility Adaptive Trailing Stop:** A "Chandelier Exit" mechanism that moves upward with price but never downward, locking in profits while giving the trade room to breathe.
* **Backtest Performance:** Tested on high-beta assets (e.g., RNDR, FET) between 2024-2026. The strategy demonstrated a Net Profit of ~164% while maintaining a significantly lower Max Drawdown compared to a Buy & Hold strategy, proving its efficacy in capital preservation during market corrections.

## How to Use
To implement this strategy on TradingView:

1.  Open the chart of the asset you wish to analyze.
2.  Open the **Pine Editor** tab at the bottom of the screen.
3.  Copy the source code from this repository.
4.  Paste the code into the editor and click **"Add to Chart"**.
5.  Adjust the `ATR Multiplier` in the settings menu to fit your specific risk tolerance (Default is 3.0).

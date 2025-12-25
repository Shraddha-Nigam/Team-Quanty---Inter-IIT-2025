# Intraday Equity Trading Strategy

## Disclaimer

This project is for **academic and educational purposes only** and does not constitute financial advice.

A **systematic, ML-assisted intraday trading strategy** developed for the **Inter IIT Quantitative Trading Problem Statement**. The project demonstrates end-to-end quant workflow: feature design, signal generation, execution logic, and risk management.

## Strategy Objective

To identify **high-probability intraday long opportunities** in liquid Indian equities while maintaining **strict risk controls** and avoiding overnight exposure.

## Trading Universe

* **NIFTY 100 stocks**
  
 Chosen for liquidity, tight spreads, and reliable intraday price discovery

## Signal Generation Framework

The strategy converts intraday price behavior into structured signals using technical features that capture:

* **Momentum** (short-horizon returns)
* **Trend & strength** (RSI, ADX)
* **Price positioning** (EMA and VWAP ratios)
* **Volatility dynamics**

These features are input into a **Random Forest classifier**, which outputs a binary decision:

* `1` → Favorable intraday long setup
* `0` → No trade

The model is intentionally kept shallow to reduce overfitting and ensure stable, interpretable decisions.

## Execution Logic

* **Entry**: Open a long position when the model predicts a Buy signal
* **Exit** (first trigger wins):

  * Stop-loss at −3%
  * Take-profit at +5%
  * Signal reversal (model confidence lost)
  * Forced end-of-day square-off (3:15 PM)

Only one position per stock is allowed at any time.

## Portfolio Construction & Risk Management

* Capital allocated across all active signals
* **Maximum 30% allocation per stock** to control concentration risk
* Fully intraday strategy with no overnight positions

This structure ensures bounded downside risk and controlled portfolio volatility.

## Performance Evaluation

Strategy performance is evaluated using industry-standard metrics:

* Total Return
* Sharpe Ratio (risk-adjusted performance)
* Maximum Drawdown
* Win Rate and Profit Factor

These metrics validate both **profitability** and **risk efficiency** of the approach.

## Key Takeaways

* Demonstrates practical application of ML in intraday trading
* Emphasizes **risk-first design** over raw return maximization
* Suitable as a prototype for further enhancement (cost modeling, shorting, ensemble signals)

## Dataset link
https://drive.google.com/file/d/1R3mrQ-GUCc9ccGVUed3vzp0Ahp77Mb-T/view?usp=sharing

## How to Reproduce Results
To obtain the exact results reported in the presentation and notebook, follow the steps below.

1. Clone the Repository
   
2. Dataset Setup:
   
    The intraday OHLCV dataset is provided as a compressed archive hosted on Google Drive.

    Download the archive from the Drive link (as shared separately).

    Extract the contents locally.

    After extraction, ensure the folder structure matches the paths expected in the notebook.

    Do NOT rename files or folders, as the notebook loads data programmatically.

3. Environment Setup:
    Install the required Python libraries

4. Run the Strategy Notebook:

  The notebook performs:
  
   * Data loading and filtering
   * Feature engineering
   * Model training and signal generation
   * Trade execution with risk management
   * Performance metric computation and visualizations

5. Output Verification

  The generated performance metrics, trade logs, and plots should match the results presented in the PPT
  
  All positions are squared off intraday, and returns are computed after applying stop-loss and take-profit rules


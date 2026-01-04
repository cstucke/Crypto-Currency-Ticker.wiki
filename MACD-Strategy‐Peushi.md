# MACD Trading Strategy - Complete Documentation

**Author:** Peushi Ariyawansa  
**Branch:** Peushi  
**Status:** Complete  
**Performance:** 3.46% profit (7-day backtest) - Best performing strategy

---

## Table of Contents

1. [Overview](#overview)
2. [Quick Start](#quick-start)
3. [User Guide](#user-guide)
4. [API Reference](#api-reference)
5. [Performance Results](#performance-results)
6. [Contributing Guide](#contributing-guide)

---

# Overview

## What is MACD?

**For Non-Technical Users:**  
MACD (Moving Average Convergence Divergence) is a trading indicator that helps decide when to buy or sell cryptocurrency:
- **Buy Signal:** When the indicator suggests prices might go up
- **Sell Signal:** When the indicator suggests prices might go down
- **Hold Signal:** When there's no clear signal

**For Developers:**  
MACD is a trend-following momentum indicator using two EMAs:
- **MACD Line** = Fast EMA (12) - Slow EMA (26)
- **Signal Line** = 9-period EMA of MACD Line
- **Signals:** Golden Cross (buy) / Death Cross (sell)

## Why Use MACD?

**Advantages:**
- Clear buy/sell signals  
- Industry standard (since 1970s)  
- Works in trending markets  
- No emotional trading  

**Limitations:**
- Lagging indicator  
- Struggles in sideways markets  
- Best combined with other indicators  

---

# Quick Start

## Installation

```bash
# 1. Clone repository
git clone https://github.com/cstucke/Crypto-Currency-Ticker.git
cd Crypto-Currency-Ticker

# 2. Create virtual environment
python -m venv .venv

# 3. Activate (Windows)
.venv\Scripts\activate

# 3. Activate (Mac/Linux)
source .venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt
```

## Test the Strategy

```bash
# Test MACD only (7 days)
python test_macd.py --strategy macd --start-date "7 days ago UTC"

# Compare all strategies
python test_macd.py --strategy all --start-date "7 days ago UTC"

# Test different periods
python test_macd.py --strategy macd --start-date "30 days ago UTC"
```

## Basic Code Example

```python
from src.trading.macd_strategy import MACDStrategy
from src.api.binance_client import get_binance_client

# Initialize
strategy = MACDStrategy(fast_period=12, slow_period=26, signal_period=9)
client = get_binance_client()

# Get data and generate signals
klines = client.get_historical_klines('BTCUSDT', '15m', '7 days ago UTC')
signals = strategy.generate_signals(klines)

# Find buy/sell signals
buys = signals[signals['positions'] == 1.0]
sells = signals[signals['positions'] == -1.0]
print(f"Buy signals: {len(buys)}, Sell signals: {len(sells)}")
```

---

# User Guide

## For Beginners: Step-by-Step

### Step 1: What You Need
- Computer (Windows/Mac/Linux)
- Python 3.8+ installed
- Internet connection
- 30 minutes for setup

### Step 2: Run Your First Test

After installation, run:
```bash
python test_macd.py --strategy macd --start-date "7 days ago UTC"
```

### Step 3: Understanding the Results

You'll see output like:
```
Testing MACD Strategy
Initial Capital: $10,000.00
Final Capital: $10,345.92
Profit: $345.92
Profit Percentage: 3.46%
```

**What this means:**
- Started with $10,000 (virtual money)
- Ended with $10,345.92
- Made $345.92 profit (3.46%)
- This is BACKTESTING (not real money)

### Profit Percentage Guide

| Percentage | Rating | Meaning |
|------------|--------|---------|
| +5% or more | Excellent | Very strong |
| +2% to +5% | Good | Solid profit |
| 0% to +2% | Okay | Slight profit |
| -2% to 0% | Neutral | Break-even |
| Below -2% | Poor | Not working well |

### Tips for Best Results

1. **Test multiple time periods:**
   ```bash
   python test_macd.py --strategy macd --start-date "7 days ago UTC"
   python test_macd.py --strategy macd --start-date "30 days ago UTC"
   python test_macd.py --strategy macd --start-date "3 months ago UTC"
   ```

2. **Compare with other strategies:**
   ```bash
   python test_macd.py --strategy all --start-date "30 days ago UTC"
   ```

3. **Understand market conditions:**
   - MACD works best when prices are trending
   - MACD struggles when prices move sideways

## Troubleshooting

### "ModuleNotFoundError: No module named 'binance'"
```bash
pip install python-binance pandas
```

### "Command not found: python"
Try using `python3` instead:
```bash
python3 test_macd.py --strategy macd
```

### Virtual environment not activated
Make sure you see (.venv) at the start of your command line:
```bash
# Windows
.venv\Scripts\activate

# Mac/Linux
source .venv/bin/activate
```

---

# API Reference

## Class: MACDStrategy

**File:** `src/trading/macd_strategy.py`

### Constructor

```python
MACDStrategy(fast_period=12, slow_period=26, signal_period=9)
```

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `fast_period` | int | 12 | Fast EMA period (must be < slow_period) |
| `slow_period` | int | 26 | Slow EMA period (must be > fast_period) |
| `signal_period` | int | 9 | Signal line EMA period |

**Example:**
```python
# Standard MACD
strategy = MACDStrategy()

# Custom parameters (more sensitive)
strategy = MACDStrategy(fast_period=8, slow_period=17, signal_period=7)
```

### Methods

#### calculate_ema(data, period)

Calculate Exponential Moving Average.

```python
def calculate_ema(self, data: pd.Series, period: int) -> pd.Series
```

**Parameters:**
- `data` (pd.Series): Price data series
- `period` (int): Number of periods for EMA

**Returns:** pd.Series with EMA values

**Example:**
```python
import pandas as pd
prices = pd.Series([100.0, 102.5, 101.0, 103.0, 105.5])
ema = strategy.calculate_ema(prices, 12)
```

#### generate_signals(klines)

Generate trading signals based on MACD crossovers.

```python
def generate_signals(self, klines: list) -> pd.DataFrame
```

**Parameters:**
- `klines` (list): Raw kline data from Binance API

**Returns:** DataFrame with these columns:

| Column | Type | Description |
|--------|------|-------------|
| `timestamp` | int | Unix timestamp (milliseconds) |
| `open`, `high`, `low`, `close` | float | OHLC prices |
| `volume` | float | Trading volume |
| `ema_fast` | float | Fast EMA (12-period) |
| `ema_slow` | float | Slow EMA (26-period) |
| `macd_line` | float | MACD indicator line |
| `signal_line` | float | Signal line for crossovers |
| `macd_histogram` | float | MACD - Signal line |
| `signal` | int | Current position: 1 (bullish), -1 (bearish), 0 (neutral) |
| `positions` | float | Trade signal: 1.0 (buy), -1.0 (sell), 0.0 (hold) |

**Signal Interpretation:**
- `positions == 1.0` = **BUY** (Golden Cross)
- `positions == -1.0` = **SELL** (Death Cross)
- `positions == 0.0` = **HOLD** (No change)

**Example:**
```python
klines = client.get_historical_klines('BTCUSDT', '15m', '7 days ago UTC')
signals = strategy.generate_signals(klines)

# Find buy signals
buy_signals = signals[signals['positions'] == 1.0]
for idx, row in buy_signals.iterrows():
    print(f"Buy at ${row['close']} on {row['timestamp']}")
```

## Integration Examples

### With Backtester

```python
from src.trading.backtest import Backtester
from src.trading.macd_strategy import MACDStrategy
from src.api.binance_client import get_binance_client
from config import settings

client = get_binance_client()
strategy = MACDStrategy()

backtester = Backtester(
    client=client,
    strategy=strategy,
    symbol=settings.SYMBOL,
    interval=settings.INTERVAL,
    start_date='30 days ago UTC'
)
backtester.run()
```

### With Main Application

Add to `main.py` STRATEGIES dictionary:

```python
from src.trading.macd_strategy import MACDStrategy

STRATEGIES = {
    # ... existing strategies ...
    "macd": {
        "name": "MACD Strategy",
        "class": MACDStrategy,
        "params": {
            "fast_period": 12,
            "slow_period": 26,
            "signal_period": 9
        },
    },
}
```

Run via command line:
```bash
python main.py --strategy macd --mode backtest --start-date "7 days ago UTC"
```

## Error Handling

### ValueError: fast_period >= slow_period

**Cause:** Invalid parameters

**Solution:**
```python
# Incorrect
strategy = MACDStrategy(fast_period=26, slow_period=12)

# Correct
strategy = MACDStrategy(fast_period=12, slow_period=26)
```

### ValueError: klines data cannot be empty

**Cause:** No data or empty list passed

**Solution:**
```python
klines = client.get_historical_klines('BTCUSDT', '15m', '7 days ago UTC')
if not klines or len(klines) == 0:
    print("No data available")
else:
    signals = strategy.generate_signals(klines)
```

## Performance

| Klines | Processing Time | Memory |
|--------|----------------|--------|
| 100 | ~10ms | ~10 KB |
| 1,000 | ~50ms | ~100 KB |
| 10,000 | ~500ms | ~1 MB |

**Complexity:**
- Time: O(n) where n = number of klines
- Space: O(n) for DataFrame

---

# Performance Results

## 7-Day Backtest (BTCUSDT, 15m interval)

| Metric | Value |
|--------|-------|
| Initial Capital | $10,000.00 |
| Final Capital | $10,345.92 |
| **Profit** | **$345.92** |
| **Profit %** | **3.46%** |
| Buy Signals | 30 |
| Sell Signals | 29 |

## Strategy Comparison

When tested over the same 7-day period:

| Rank | Strategy | Profit | Profit % | Performance vs MACD |
|------|----------|--------|----------|---------------------|
| 1st | **MACD** | $345.92 | **3.46%** | - |
| 2nd | Moving Average | $239.39 | 2.39% | -44% |
| 3rd | RSI | $153.69 | 1.54% | -125% |

**MACD is the best performing strategy.**

## How MACD Works

### Algorithm Steps

1. Calculate Fast EMA (12-period) from closing prices
2. Calculate Slow EMA (26-period) from closing prices
3. MACD Line = Fast EMA - Slow EMA
4. Signal Line = 9-period EMA of MACD Line
5. Histogram = MACD Line - Signal Line
6. Buy when MACD crosses above Signal
7. Sell when MACD crosses below Signal

### Visual Explanation

```
Price trending up:
  MACD Line crosses above Signal Line → BUY

Price trending down:
  MACD Line crosses below Signal Line → SELL
```

---

# Contributing Guide

## Adding Your Own Strategy

### Step-by-Step Process

1. **Create branch:**
   ```bash
   git checkout -b your-name-strategy
   ```

2. **Create strategy file:** `src/trading/your_strategy.py`

3. **Implement class:**
   ```python
   from src.trading.strategy import TradingStrategy
   
   class YourStrategy(TradingStrategy):
       def __init__(self, param1, param2):
           # Initialize parameters
           pass
       
       def generate_signals(self, klines):
           # Your logic here
           # Must return DataFrame with 'signal' and 'positions' columns
           pass
   ```

4. **Test it:**
   ```bash
   python test_macd.py --strategy yourstrat
   ```

5. **Document it:**
   - Add docstrings to your code
   - Update this wiki with your strategy

6. **Commit and push:**
   ```bash
   git add src/trading/your_strategy.py
   git commit -m "Add YourStrategy implementation"
   git push origin your-name-strategy
   ```

## Code Standards

### Requirements:
- Inherit from `TradingStrategy`
- Implement `generate_signals(klines)` method
- Return DataFrame with `signal` and `positions` columns
- Add docstrings to all methods
- Use descriptive variable names
- Add logging statements

### Example Template:

```python
"""
Strategy Name - Brief description

Author: Your Name
Date: Current Date
"""

import pandas as pd
from src.utils.logger import get_logger
from src.trading.strategy import TradingStrategy

logger = get_logger(__name__)

class YourStrategy(TradingStrategy):
    """
    Your strategy description.
    
    Attributes:
        param1 (int): Description
        param2 (int): Description
    """
    
    def __init__(self, param1=10, param2=20):
        """Initialize strategy with parameters."""
        self.param1 = param1
        self.param2 = param2
        logger.info(f"Initialized YourStrategy: {param1}/{param2}")
    
    def generate_signals(self, klines):
        """
        Generate trading signals.
        
        Args:
            klines (list): Raw kline data from Binance
            
        Returns:
            pd.DataFrame: Signals with 'positions' column
        """
        logger.info("Generating signals for YourStrategy")
        
        # Parse data
        df = pd.DataFrame(klines, columns=[
            'timestamp', 'open', 'high', 'low', 'close', 'volume',
            'close_time', 'quote_asset_volume', 'number_of_trades',
            'taker_buy_base_asset_volume', 'taker_buy_quote_asset_volume', 'ignore'
        ])
        df['close'] = pd.to_numeric(df['close'])
        
        # Calculate indicators
        # ... your logic ...
        
        # Generate signals
        df['signal'] = 0
        # ... your signal logic ...
        
        # Position changes
        df['positions'] = df['signal'].diff()
        
        return df
```

## Git Workflow

### Commit Message Format

```bash
# Good commit messages
git commit -m "Add Bollinger Bands strategy implementation"
git commit -m "Fix MACD calculation edge case"
git commit -m "Update documentation with examples"

# Bad commit messages
git commit -m "update"
git commit -m "fix"
git commit -m "changes"
```

### Keeping Branch Updated

```bash
# Sync with main regularly
git checkout main
git pull origin main
git checkout your-branch
git merge main
git push
```

---

# Important Disclaimers

## Educational Purpose

This project is for **educational purposes only** as part of a versioning tools assignment.

## Risk Warning

- Cryptocurrency trading involves substantial risk
- You can lose all invested capital
- Past performance does NOT guarantee future results
- This is NOT financial advice
- Never invest more than you can afford to lose
- Always do your own research
- Consult a qualified financial advisor before trading

## No Guarantees

The MACD strategy:
- Does NOT guarantee profits
- Is NOT foolproof
- Is ONE tool among many
- Should be combined with other analysis
- Requires understanding of markets

---

# Additional Resources

## Learning Materials

**Books:**
- "Technical Analysis of the Financial Markets" by John Murphy
- "Technical Analysis: Power Tools for Active Investors" by Gerald Appel

**Online:**
- [Investopedia - MACD](https://www.investopedia.com/terms/m/macd.asp)
- [Binance API Documentation](https://binance-docs.github.io/apidocs/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)

**Videos:**
- Search YouTube: "MACD indicator explained"
- Search YouTube: "How to use MACD for trading"

## Practice Tips

1. Use this tool to backtest different periods
2. Try to predict signals before running tests
3. Compare predictions with actual results
4. Experiment with different parameters
5. Combine MACD with other indicators

---

# Project Information

**Repository:** https://github.com/cstucke/Crypto-Currency-Ticker  
**Author:** Peushi Ariyawansa  
**Branch:** Peushi  
**Implementation:** `src/trading/macd_strategy.py`  
**Test Script:** `test_macd.py`  

**Team:**
- Armand Vieau
- Charles Stucke
- Karma Soliman
- Minkyu Shim
- Peushi Ariyawansa
- Tristan Gandiboyina

---

# Future Improvements and Planned Features

The MACD strategy is functional and complete, but there are several enhancements that could be added in future versions:

## Planned Enhancements

### Visualization
- **Interactive price charts** showing MACD line and signal line overlays
- **Candlestick charts** with buy/sell signals marked on the graph
- **MACD histogram visualization** to show divergence visually
- **Performance dashboard** with profit/loss graphs over time
- **Comparison charts** displaying multiple strategies side-by-side
- **Export to PNG/PDF** for reports and presentations

### Risk Management
- **Stop-loss implementation** to limit downside risk
- **Take-profit levels** to lock in gains automatically
- **Position sizing** based on account balance and risk tolerance
- **Maximum drawdown tracking** to monitor worst-case scenarios
- **Risk-reward ratio calculation** for each trade

### Strategy Improvements
- **Histogram divergence detection** for earlier signals
- **Multi-timeframe analysis** (e.g., confirm 15m signals with 1h trends)
- **Volume confirmation** to filter weak signals
- **Trend strength filter** to avoid choppy markets
- **Dynamic parameter optimization** based on market conditions

### Technical Enhancements
- **Real-time trading support** (currently only backtesting)
- **Automated trading execution** via Binance API
- **Paper trading mode** for risk-free practice
- **Webhook notifications** for trade signals
- **Database storage** for historical results and performance tracking

### Analytics and Reporting
- **Detailed performance metrics** (Sharpe ratio, win rate, average trade duration)
- **Trade journal** with entry/exit reasons
- **Statistical analysis** of signal accuracy
- **Monte Carlo simulation** for risk assessment
- **Comparative analysis** across multiple cryptocurrencies

### Documentation
- **Video tutorials** for setup and usage
- **Interactive examples** with Jupyter notebooks
- **Additional strategy guides** for combining MACD with other indicators

## Contributing to Future Features

If you'd like to implement any of these features:

1. Create a branch for the feature: `git checkout -b feature-name`
2. Implement and test thoroughly
3. Document your addition
4. Submit a pull request with detailed description
5. Reference this planned features list in your PR

See the [Contributing Guide](#contributing-guide) section for detailed instructions on adding features.

---

**You're now ready to use and contribute to the MACD strategy.**

*For questions or issues, create a GitHub Issue or contact the team.*
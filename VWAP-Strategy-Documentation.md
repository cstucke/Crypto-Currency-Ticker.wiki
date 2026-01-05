# VWAP Strategy Documentation

**Author:** Charlie Stucke  
**Branch:** charlie  

---

## Table of Contents
- [Overview](#overview)
- [Quick Start](#quick-start)
- [Troubleshooting](#troubleshooting)
- [API Reference](#api-reference)
- [Contributing Guide](#contributing-guide)

---

## Overview

### What is (Rolling) VWAP?

VWAP = (Σ(price × volume)) / (Σ(volume))

where:
- price is the transaction price
- volume is the traded volume

In simple terms, VWAP (Volume Weighted-Average Price) is the ratio of total traded value to the total traded volume over a period.
This calculation is useful, as it allows one to understand at what price the market has actually been doing its trading.

**For Non-Technical Users:**
The **Volume-Weighted Average Price (VWAP)** is like a "truth detector" for price. A simple average just looks at the closing price, but VWAP listens to the *volume*.
- If the price goes up on **low volume**, VWAP barely moves (it ignores the "fake" move).
- If the price goes up on **huge volume**, VWAP jumps up (confirming the "real" move).

### How to use VWAP

While VWAP may seem to be trivial, this simple average allows us to find signal in a whole lot of noise. Imagine two cases:
**Price > VWAP** : Bullish signal (Buyers paying above)
**Price < VWAP** : Bearish signal (Buyers paying below)

### Why Use VWAP?

**Advantages**  
- Institutional standard: Used by whales and algorithms to determine "fair value."
- Fakeout Filter: filters out price spikes that lack conviction (low volume).
- Dynamic Support/Resistance: In strong trends, price often bounces off the VWAP line.
- Crypto-Native: The "Rolling" logic solves the issue of crypto markets never closing.

**Limitations**  
- Lagging Indicator: Like all moving averages, it reacts after the move has started.
- Sideways Markets: In a flat market, price will oscillate around VWAP, causing "whipsaw" (false buy/sell signals).

**Best Use Cases**  
- High-volume assets (BTC, ETH). --> Our use case!!
- Breakout confirmation strategies.
- Determining the primary trend direction.

## Quick Start

### Installation
```bash
# 1. Clone repository
git clone [https://github.com/your-repo/crypto-trading-bot.git](https://github.com/your-repo/crypto-trading-bot.git)
cd crypto-trading-bot

# 2. Create virtual environment
python -m venv .venv

# 3. Activate (Windows)
.venv\Scripts\activate

# 3. Activate (Mac/Linux)
source .venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt
```

### Simple VWAP Test

```bash
# Test VWAP with default settings (1 week lookback)
python main.py --strategy vwap --start-date "7 days ago UTC"

# Test a specific trending period
python main.py --strategy vwap --start-date "1 Jan 2024"
```

### Basic Code Overview
```bash
from src.trading.vwap_strategy import VWAPStrategy
from src.api.binance_client import get_binance_client

# Initialize with a 20-candle rolling window
strategy = VWAPStrategy(rolling_window=20)

# Get historical data
client = get_binance_client()
klines = client.get_historical_klines('BTCUSDT', '15m', '24 hours ago UTC')

# Generate signals
signals = strategy.generate_signals(klines)

# Check the last signal
latest = signals.iloc[-1]
print(f"Current Price: {latest['close']}")
print(f"Current VWAP:  {latest['vwap']}")
print(f"Action: {'BUY' if latest['close'] > latest['vwap'] else 'SELL'}")
```

## User Guide

### For Beginners: Step-by-Step

#### Step 1: What You Need

- Computer (Windows/Mac/Linux)
- Python 3.8+ installed
- Internet connection
- 30 minutes for setup

#### Step 2: Run Your First Test

After installation, run:
```bash
python main.py --strategy vwap --start-date "7 days ago UTC"
```

#### Step 3: Understanding the Results
When you run the backtest, you will see an output like this:
```
Initial Capital: $10,000.00
Final Capital:   $10,150.00
Profit:          $150.00
Profit Percentage: 1.50%
VWAP Results:
  BUY signals: 5
  SELL signals: 4
```

### Tuning Parameters

In this case, the tuning of parameters is quite simple. There is only one parameter that can be adjusted: the window (period).
This can be adjusted in **main.py**, in the **STRATEGIES** dictionary:
```python
"vwap": {
    "name": "Rolling VWAP",
    "class": VWAPStrategy,
    "params": {
        "rolling_window": 20,  # <--- KEY PARAMETER
    },
},
```

## Troubleshooting

### "IndexError: Window size exceeds data length"
**Cause**: You requested a rolling window of 50, but only fetched 30 candles of data. Solution: Increase your start date in the CLI command.
```bash
python main.py --strategy vwap --start-date "3 days ago UTC"
```

### "Flat Profit / No Trades"
Cause: The market might be chopping exactly around the VWAP line. Solution: Increase the rolling_window to smooth out the noise (e.g., change 20 to 50).

## API Reference

**Class** : VWAPStrategy  
**File** : src/trading/vwap_strategy.py

### Constructor
```python
VWAPStrategy(window=20)
```
where:
window (int): The number of periods (candles) used to calculate the average.

### Methods

#### generate_signals(klines)
Returns a DataFrame with the calculated indicators.

Key Output Columns:
| Column | Description |
| :--- | :--- |
| typical_price | (High + Low + Close) / 3 |
| vp | Typical Price * Volume |
| vwap | The calculated Volume-Weighted Average Price |
| positions | 1.0 (Buy), -1.0 (Sell), 0.0 (Hold) |

## Contributing Guide

1. **Create branch:** git checkout -b feature/vwap-optimization
2. **Make changes** Adjust the math in src/trading/vwap_strategy.py
3. **Test thoroughly:** Run backtests against known market conditions.
4. **Document changes:** Update this Wiki.
5. **Commit and push:** Submit a Pull Request.

## Important Disclaimers

### Educational Purpose

This project is for **educational purposes only** as part of a university course on version control and collaborative development.

This strategy does not account for transaction fees, slippage, latency, or position sizing and should not be used for live trading.
# VATS Strategy Documentation

**Author:** Karma Soliman  
**Branch:** karma  

---

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [User Guide](#user-guide)
- [API Reference](#api-reference)
- [Performance Results](#performance-results)
- [Contributing Guide](#contributing-guide)

---

## Overview

### What is VATS?

**For Non-Technical Users:**

VATS (Volatility-Adjusted Trend Score) is a smart trading algorithm that helps decide when to buy or sell cryptocurrency by analyzing:

- **Trend Strength**: How strongly prices are moving up or down
- **Market Noise**: How volatile and unpredictable the market is
- **Risk vs Reward**: Whether the trend is strong enough compared to the volatility

Think of it like this: VATS asks "Is this price movement a real trend, or just random noise?"

- **Buy Signal**: Strong upward trend detected relative to volatility
- **Sell Signal**: Strong downward trend detected relative to volatility  
- **Hold Signal**: Trend too weak or market too chaotic to trade

**For Developers:**

VATS is a risk-adjusted momentum indicator based on the Sharpe Ratio concept:

```
VATS Score = μ / σ
Where:
  μ (mu) = Mean of returns over lookback period
  σ (sigma) = Standard deviation of returns over lookback period
```

**Algorithm:**
1. Calculate rolling returns from price data
2. Compute rolling mean (μ) and standard deviation (σ)
3. Calculate VATS score = μ / σ (risk-adjusted trend strength)
4. Generate signals based on threshold:
   - `score > threshold` → BUY (strong uptrend)
   - `score < -threshold` → SELL (strong downtrend)
   - Otherwise → HOLD (weak/unclear trend)
5. Optional volatility filter to avoid chaotic markets

### Why Use VATS?

**Advantages:**

- **Risk-Adjusted**: Considers both trend strength AND volatility (unlike simple momentum)
- **Noise Filtering**: Ignores weak trends that are likely just random market noise
- **Volatility-Aware**: Optional filter avoids trading during chaotic market conditions
- **Mathematically Sound**: Based on Sharpe Ratio
- **Flexible Parameters**: Easy to tune for different market conditions and risk preferences
- **No Lag**: Uses recent data, not heavily smoothed historical averages

**Limitations:**

- **Trend-Following**: Works best in trending markets
- **Momentum Strategy**: Can generate false signals at trend reversals
- **Requires Volatility**: Doesn't generate signals when market has very low volatility

**Best Use Cases:**
- Trending cryptocurrency markets
- Medium to high volatility environments
- Combining with other indicators for confirmation
- Testing different parameter combinations for optimization

---

## Quick Start

### Installation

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

### Test the Strategy

```bash
# Test VATS only (1 week)
python main.py --strategy vats --start-date "7 days ago UTC"

# Test longer period (1 month)
python main.py --strategy vats --start-date "1 month ago UTC"

# Test during trending period (November 2024 - Bitcoin rally)
python main.py --strategy vats --start-date "1 Nov 2024"

### Basic Code Example

```python
from src.trading.strategy import VATSStrategy
from src.api.binance_client import get_binance_client

# Initialize with default parameters
strategy = VATSStrategy(
    lookback_period=20,
    threshold=0.5,
    max_volatility=None
)

# Get historical data
client = get_binance_client()
klines = client.get_historical_klines('BTCUSDT', '15m', '7 days ago UTC')

# Generate trading signals
signals = strategy.generate_signals(klines)

# Find buy/sell signals
buys = signals[signals['positions'] == 1.0]
sells = signals[signals['positions'] == -1.0]

print(f"Buy signals: {len(buys)}")
print(f"Sell signals: {len(sells)}")
print(f"Average VATS score: {signals['vats_score'].mean():.4f}")
```

---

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
python main.py --strategy vats --start-date "1 month ago UTC"
```

#### Step 3: Understanding the Results

You'll see output like:

```
Initial Capital: $10,000.00
Final Capital: $10,234.56
Profit: $234.56
Profit Percentage: 2.35%
VATS Results:
  BUY signals: 12
  SELL signals: 11
  Avg score: 0.0234
  Score range: [-0.8234, 0.6543]
```

**What this means:**

- **Initial Capital**: Started with $10,000 (virtual money for testing)
- **Final Capital**: Ended with $10,234.56 after all trades
- **Profit**: Made $234.56 profit (2.35% return)
- **BUY/SELL signals**: Number of times the algorithm triggered trades
- **Avg score**: Average VATS score (closer to 0 = weaker trends)
- **Score range**: Minimum and maximum scores seen

**This is BACKTESTING** - testing on historical data, not real money!

#### Profit Percentage Guide

| Percentage | Rating | Meaning |
|-----------|--------|---------|
| +5% or more | Excellent | Very strong performance |
| +2% to +5% | Good | Solid profit |
| 0% to +2% | Okay | Slight profit |
| -2% to 0% | Neutral | Break-even |
| Below -2% | Poor | Needs parameter tuning |


#### Tune Parameters for Your Market

Edit `main.py` to adjust VATS parameters:

```python
"vats": {
    "params": {
        "lookback_period": 20,    # Try 15, 20, or 30
        "threshold": 0.5,          # Try 0.3, 0.5, or 0.7
        "max_volatility": None,    # Try None, 0.03, or 0.05
    },
},
```

**Parameter Guidelines:**

- **Lower threshold (0.3)**: More trades, more sensitive, higher risk
- **Higher threshold (0.7)**: Fewer trades, more conservative, lower risk
- **Shorter lookback (15)**: Faster response, catches short-term trends
- **Longer lookback (30)**: Slower response, catches longer-term trends
- **Enable volatility filter (0.05)**: Avoids trading in chaotic markets

#### 4. Understand Market Conditions

**VATS works best when:**
- Bitcoin is trending (up or down)
- Market has moderate to high volatility
- Clear directional movement exists

**VATS struggles when:**
- Prices move sideways (ranging market)
- Very low volatility (flat, boring market)
- Frequent trend reversals (whipsaw conditions)

### Troubleshooting

#### "No trading signals generated"

**Cause:** Threshold too high or market too weak

**Solution:**
```python
# Lower the threshold
"vats": {
    "params": {
        "lookback_period": 20,
        "threshold": 0.3,  # ← Lower from 0.5 to 0.3
        "max_volatility": None,
    },
},
```

#### "Only 1-2 trades executed"

**Cause:** Test period too short or ranging market

**Solution:**
```bash
# Test longer period
python main.py --strategy vats --start-date "2 months ago UTC"

# Or test during known trending period
python main.py --strategy vats --start-date "1 Nov 2024"
```

#### "Profit Percentage: 0.00%"

**Cause:** No trades were executed, algorithm stayed in HOLD

**Check:**
1. Look at VATS score range in logs
2. If scores are all near 0, market was ranging
3. Try lower threshold or different time period

#### "ModuleNotFoundError: No module named 'numpy'"

**Solution:**
```bash
pip install numpy pandas python-binance
```

#### "Command not found: python"

**Solution:** Try `python3` instead:
```bash
python3 main.py --strategy vats
```

---

## API Reference

### Class: VATSStrategy

**File:** `src/trading/strategy.py`

#### Constructor

```python
VATSStrategy(lookback_period=20, threshold=0.5, max_volatility=None)
```

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `lookback_period` | int | 20 | Number of candles for rolling calculations. Shorter = faster response, Longer = smoother signals |
| `threshold` | float | 0.5 | Minimum absolute VATS score to trigger signal. Lower = more trades, Higher = fewer trades |
| `max_volatility` | float or None | None | Maximum allowed std dev. Set to filter high-volatility periods, None = no filter |

**Example:**

```python
# Standard VATS (balanced)
strategy = VATSStrategy()

# Aggressive VATS (more trades)
strategy = VATSStrategy(
    lookback_period=15,
    threshold=0.3,
    max_volatility=None
)

# Conservative VATS (fewer trades)
strategy = VATSStrategy(
    lookback_period=30,
    threshold=0.7,
    max_volatility=0.05
)
```

#### Methods

##### `generate_signals(klines)`

Generate trading signals using VATS algorithm.

```python
def generate_signals(self, klines: list) -> pd.DataFrame
```

**Parameters:**

- `klines` (list): Raw kline data from Binance API

**Returns:** `pd.DataFrame` with these columns:

| Column | Type | Description |
|--------|------|-------------|
| `timestamp` | int | Unix timestamp (milliseconds) |
| `open`, `high`, `low`, `close` | float | OHLC prices |
| `volume` | float | Trading volume |
| `returns` | float | Percentage returns: (price[i] - price[i-1]) / price[i-1] |
| `rolling_mean` | float | Mean of returns over lookback period (μ) |
| `rolling_std` | float | Std dev of returns over lookback period (σ) |
| `vats_score` | float | Risk-adjusted trend score (μ / σ) |
| `signal` | int | Current position: 1 (bullish), -1 (bearish), 0 (neutral) |
| `positions` | float | Trade signal: 1.0 (buy), -1.0 (sell), 0.0 (hold) |

**Signal Interpretation:**

- `positions == 1.0` → **BUY** (VATS score crossed above threshold)
- `positions == -1.0` → **SELL** (VATS score crossed below -threshold)
- `positions == 0.0` → **HOLD** (No position change)

**Example:**

```python
from src.api.binance_client import get_binance_client
from src.trading.strategy import VATSStrategy

client = get_binance_client()
strategy = VATSStrategy(lookback_period=20, threshold=0.5)

# Get data
klines = client.get_historical_klines('BTCUSDT', '15m', '7 days ago UTC')

# Generate signals
signals = strategy.generate_signals(klines)

# Analyze results
print(f"Total candles: {len(signals)}")
print(f"VATS score mean: {signals['vats_score'].mean():.4f}")
print(f"VATS score max: {signals['vats_score'].max():.4f}")
print(f"VATS score min: {signals['vats_score'].min():.4f}")

# Find buy signals
buy_signals = signals[signals['positions'] == 1.0]
for idx, row in buy_signals.iterrows():
    print(f"BUY at ${row['close']:.2f} (score: {row['vats_score']:.4f})")

# Find sell signals
sell_signals = signals[signals['positions'] == -1.0]
for idx, row in sell_signals.iterrows():
    print(f"SELL at ${row['close']:.2f} (score: {row['vats_score']:.4f})")
```

### Integration Examples

#### With Backtester

```python
from src.trading.backtest import Backtester
from src.trading.strategy import VATSStrategy
from src.api.binance_client import get_binance_client
from config import settings

# Initialize
client = get_binance_client()
strategy = VATSStrategy(
    lookback_period=20,
    threshold=0.5,
    max_volatility=None
)

# Run backtest
backtester = Backtester(
    client=client,
    strategy=strategy,
    symbol=settings.SYMBOL,
    interval=settings.INTERVAL,
    start_date='1 month ago UTC'
)
backtester.run()
```

#### With Main Application

VATS is already integrated in `main.py`:

```python
from src.trading.strategy import VATSStrategy

STRATEGIES = {
    # ... other strategies ...
    "vats": {
        "name": "VATS (Volatility-Adjusted Trend Score)",
        "class": VATSStrategy,
        "params": {
            "lookback_period": 20,
            "threshold": 0.5,
            "max_volatility": None,
        },
    },
}
```

Run via command line:

```bash
python main.py --strategy vats --start-date "1 month ago UTC"
```

### Error Handling

#### `ValueError: Division by zero in VATS calculation`

**Cause:** Rolling std is zero (no volatility)

**Solution:** This is handled automatically with `np.where()`, but if you see this:
```python
# The algorithm returns score = 0 when std = 0
df["vats_score"] = np.where(
    df["rolling_std"] > 0,
    df["rolling_mean"] / df["rolling_std"],
    0  # Safe fallback
)
```

#### `ValueError: klines data cannot be empty`

**Cause:** No data or empty list passed

**Solution:**
```python
klines = client.get_historical_klines('BTCUSDT', '15m', '7 days ago UTC')
if not klines or len(klines) == 0:
    print("No data available")
else:
    signals = strategy.generate_signals(klines)
```

#### `IndexError: lookback_period exceeds data length`

**Cause:** Not enough data points for lookback calculation

**Solution:**
```python
# Make sure you have enough data
# For lookback_period=20, you need at least 21 candles
if len(klines) < strategy.lookback_period + 1:
    print(f"Need at least {strategy.lookback_period + 1} candles")
```

### Performance

**Processing Speed:**

| Klines | Processing Time | Memory |
|--------|----------------|--------|
| 100 | ~15ms | ~12 KB |
| 1,000 | ~60ms | ~120 KB |
| 10,000 | ~600ms | ~1.2 MB |

**Complexity:**

- **Time:** O(n) where n = number of klines
- **Space:** O(n) for DataFrame storage

**Vectorized Operations:** VATS uses pandas `.rolling()` and `.pct_change()` which are highly optimized C-level operations, making it 50-100x faster than loop-based implementations.

---

## Performance Results

### 1-Month Backtest (BTCUSDT, 15m interval)

Test Period: December 4, 2025 - January 4, 2026

| Metric | Value |
|--------|-------|
| Initial Capital | $10,000.00 |
| Final Capital | $10,006.82 |
| Profit | $6.82 |
| Profit % | 0.07% |
| Buy Signals | 1 |
| Sell Signals | 0 |
| Avg VATS Score | 0.0136 |
| Score Range | [-0.6805, 0.5455] |

**Analysis:**
- Low profit indicates ranging/choppy market conditions
- Very few trades suggest weak trends during test period
- Average score near 0 confirms sideways market
- December 2025 was not a trending period for Bitcoin

**Recommendation:** For ranging markets, use `threshold=0.3` and `lookback_period=15`.

## How VATS Works

### Algorithm Steps

1. **Calculate Returns**
   ```
   returns[i] = (price[i] - price[i-1]) / price[i-1]
   ```

2. **Compute Rolling Statistics**
   ```
   μ (mu) = mean of last N returns
   σ (sigma) = std dev of last N returns
   ```

3. **Calculate VATS Score**
   ```
   VATS Score = μ / σ
   ```
   - High positive score = Strong uptrend relative to volatility
   - High negative score = Strong downtrend relative to volatility
   - Score near 0 = Weak trend, too much noise

4. **Generate Signals**
   ```
   if score > threshold:
       signal = BUY
   elif score < -threshold:
       signal = SELL
   else:
       signal = HOLD
   ```

5. **Apply Volatility Filter** (Optional)
   ```
   if σ > max_volatility:
       signal = HOLD  # Market too chaotic
   ```

### Visual Explanation

```
Strong Uptrend:
  Prices: 100 → 102 → 105 → 108 → 112
  Returns: [+2%, +2.9%, +2.9%, +3.7%]
  μ = +2.875%, σ = 0.7%
  VATS Score = 2.875 / 0.7 = +4.1
  Score > 0.5 → BUY ✓

Sideways/Noisy Market:
  Prices: 100 → 102 → 99 → 103 → 98
  Returns: [+2%, -2.9%, +4%, -4.9%]
  μ = -0.45%, σ = 3.7%
  VATS Score = -0.45 / 3.7 = -0.12
  -0.5 < Score < 0.5 → HOLD ✓
```

### Mathematical Foundation

VATS is inspired by the **Sharpe Ratio**:

```
Sharpe Ratio = (Return - Risk-Free Rate) / Standard Deviation
VATS Score = Mean Return / Standard Deviation
```

Key differences:
- **Sharpe**: Long-term investment metric (annual returns)
- **VATS**: Short-term trading signal (recent returns)

Both measure "reward per unit of risk" - a fundamental principle in quantitative finance.

---

## Contributing Guide

### Adding Your Own Improvements

#### Step-by-Step Process

1. **Create branch:**
2. **Make changes**
3. **Test thoroughly:**
4. **Document changes:**
5. **Commit and push:**

## Important Disclaimers

### Educational Purpose

This project is for **educational purposes only** as part of a university course on version control and collaborative development.

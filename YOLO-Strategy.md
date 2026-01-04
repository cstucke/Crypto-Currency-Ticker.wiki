## Overview

The YOLO Strategy is a momentum-based trading algorithm that capitalizes on volatile price movements within individual candlesticks. It's designed specifically for cryptocurrency markets where rapid price swings are common.

**Strategy Type:** Momentum / Volatility  
**Best Timeframe:** 15m - 1h  
**Author:** Tristan Gandibyina  
**Branch:** Tristan  

---

## Table of Contents

- [How It Works](#how-it-works)
- [How to Run](#how-to-run)
- [Usage Examples](#usage-examples)
- [Performance Tips](#performance-tips)
- [Configuration Examples](#configuration-examples)
- [Pros & Cons](#pros--cons)
- [FAQ](#faq)

---

## How It Works

### Core Logic

The YOLO Strategy monitors percentage price changes within each candle and generates signals when movements exceed specified thresholds:

1. **Calculate Percentage Change:**
   ```
   pct_change = ((close_price - open_price) / open_price) × 100
   ```

2. **Buy Signal (Dip Detection):**
   - Triggered when: `pct_change ≤ -dip_threshold`
   - Example: Price drops 3% or more in a 15-minute candle

3. **Sell Signal (Rip Detection):**
   - Triggered when: `pct_change ≥ rip_threshold`
   - Example: Price pumps 3% or more in a 15-minute candle

### Signal Flow

```
Price drops 3%+ in one candle  →  BUY signal  →  Enter position
         ↓
    Hold position
         ↓
Price pumps 3%+ in one candle  →  SELL signal  →  Exit position
```

---

## How to Run

### Step 1: Clone and Navigate to Repository

```bash
# Clone the repository
git clone https://github.com/yourusername/Crypto-Currency-Ticker.git
cd Crypto-Currency-Ticker
```

### Step 2: Switch to the Tristan Branch

```bash
# Switch to the tristan branch where YOLO strategy is implemented
git checkout tristan

# Verify you're on the correct branch
git branch
```

### Step 3: Set Up Virtual Environment

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
# Install required packages
pip install -r requirements.txt
```

### Step 5: Configure Environment (Optional for Backtesting)

For backtesting, you don't need API keys. If you want to set them up anyway go to this [link](https://testnet.binance.vision/) and connect ur github account:

```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and add your credentials (optional for backtesting)
# BINANCE_API_KEY=your_api_key
# BINANCE_API_SECRET=your_api_secret
```

### Step 6: Run the Strategy

```bash

# Run over 1 month for more comprehensive results
python main.py --strategy yolo --mode backtest --start-date "1 month ago UTC"

# Run over 1 year for quick testing
python main.py --strategy yolo --mode backtest --start-date "1 year ago UTC"
```

### Expected Output

```
INFO - Loading strategy: YOLO Strategy - Buy the Dip, YOLO the Rip
INFO - Strategy loaded successfully
INFO - Running in backtest mode
INFO - Starting backtest...
INFO - Fetching historical klines for BTCUSDT with interval 15m
INFO - Generating trading signals for YOLO Strategy
INFO - Simulating trades...
INFO - Buying at 95234.56 on ...
INFO - Selling at 96789.12 on ...
INFO - Backtest finished. Results:
INFO - Initial Capital: 10000
INFO - Final Capital: 16767.00
INFO - Profit: 6767
INFO - Profit Percentage: 67.67%
```

---

### Test Different Time Periods

```bash
# Short-term test (1 day)
python main.py --strategy yolo --mode backtest --start-date "1 day ago UTC"

# Medium-term test (1 week)
python main.py --strategy yolo --mode backtest --start-date "1 week ago UTC"

# Long-term test (1 month)
python main.py --strategy yolo --mode backtest --start-date "1 month ago UTC"

# Extended test (3 months)
python main.py --strategy yolo --mode backtest --start-date "3 months ago UTC"
```

---

## Performance Tips

### Cryptocurrency-Specific Settings

| Asset | Recommended Thresholds | Reasoning |
|-------|----------------------|-----------|
| **BTC** | 2.5% - 3.5% | Moderate volatility |
| **ETH** | 3.0% - 4.0% | Similar to BTC |
| **Large Cap Altcoins** | 4.0% - 6.0% | Higher volatility |
| **Small Cap Altcoins** | 5.0% - 8.0% | Extreme volatility |

### Timeframe Selection

| Timeframe | Threshold | Trade Frequency | Best For |
|-----------|-----------|-----------------|----------|
| **5m** | 1.5% - 2.0% | Very High | Day trading |
| **15m** | 2.5% - 3.5% | High | Active trading |
| **1h** | 3.5% - 5.0% | Medium | Swing trading |
| **4h** | 5.0% - 7.0% | Low | Position trading |

### Market Condition Guide

**When to use ts:**
- High volatility periods
- Trending markets with pullbacks
- News-driven events (Fed announcements, major crypto news)
- Bull/bear markets with price swings

**When NOT to use ts:**
- sideways markets
- After major crashes (catching falling knives)
- During holidays (low liquidity)
- Assets with wide bid-ask spreads

---

## Configuration Examples

### Example 1: Conservative Bitcoin Trading

Edit `main.py`:

```python
"yolo": {
    "name": "YOLO Strategy",
    "class": YOLOStrategy,
    "params": {
        "dip_threshold": 5.0,
        "rip_threshold": 5.0,
    },
},
```

**Result:** Fewer trades, only catches major moves
- Trades per week: 2-5
- Win rate: Higher (more significant moves)
- Good for: Set-and-forget trading

### Example 2: Aggressive Trading

```python
"params": {
    "dip_threshold": 2.0,
    "rip_threshold": 2.0,
}
```

**Result:** Many trades, catches small moves
- Trades per week: 15-30
- Win rate: Lower (more noise)
- Good for: Active monitoring

### Example 3: Asymmetric Risk/Reward

```python
"params": {
    "dip_threshold": 4.0,  # Wait for bigger dips
    "rip_threshold": 2.0,  # Take profits quickly
}
```

**Result:** Conservative entry, quick exits
- Good for: Risk-averse traders
- Strategy: Cut losses early, take profits fast

### Example 4: Let Winners Run

```python
"params": {
    "dip_threshold": 2.0,  # Quick entries
    "rip_threshold": 6.0,  # Hold for big gains
}
```

**Result:** Fast entry, patient exits
- Good for: Momentum traders
- Strategy: Catch moves early, ride them out

---

## Pros & Cons

### Advantages

1. **Simple Logic**

2. **Fast Execution**

3. **Captures Volatility**

4. **Highly Customizable**

5. **No Lookahead Bias**

### Disadvantages

1. **Requires Volatility**

2. **Transaction Costs**

3. **No Trend Filter**

4. **Whipsaw Risk**

5. **News Sensitivity**

---

## FAQ

### Q: Why is my profit 0%?

**A:** No trades were triggered. This happens when:
- Market wasn't volatile enough
- Test period too short
- Thresholds too high

**Solutions:**
- Test longer period: `--start-date "1 month ago UTC"`
- Lower thresholds to 2.0% or 1.5% in `main.py`
- Try different timeframes (1h instead of 15m)

### Q: What's the optimal threshold?

**A:** It depends on:
- Your asset's volatility
- Your timeframe
- Your risk tolerance
- Transaction costs

Run backtests with different values and compare results.

### Q: Can I use this with stocks?

**A:** Not recommended. This strategy is designed for crypto's high volatility. Stocks typically don't have 3%+ intraday moves frequently enough.

### Q: How do I optimize parameters?

**A:** Test different combinations:

```python
# Try these threshold combinations:
# 2.0, 2.5, 3.0, 3.5, 4.0, 5.0

# Run backtests for each and compare:
# - Total profit
# - Number of trades
# - Win rate
# - Maximum drawdown
```

### Q: Does this work in bear markets?

**A:** Yes, but be cautious:
- Consider increasing thresholds (5%+)
- Avoid catching falling knives
- Better for trading bounces than buying bottoms

### Q: What about transaction fees?

**A:** Very important consideration:
- Each trade costs ~0.1% on Binance
- 10 trades = 1% in fees
- Need >1% profit per trade to break even
- Consider reducing trade frequency

### Q: Can I combine with other strategies?

**A:** Yes, some ideas:
- Use YOLO for entries, MA for exits
- Use RSI to confirm YOLO signals
- Use YOLO only during specific hours
- Combine with volume filters

---
# Moving Average Crossover & RSI Strategies Documentation

This page explains the **technical implementation** of the trading strategies used in this project.  
Both strategies inherit from a base `TradingStrategy` class and use **Klines (candlestick data)** to generate **buy and sell signals**.

---

## 1. Moving Average Crossover Strategy

The **Moving Average Crossover** is a **trend-following strategy**.  
It uses two moving averages with different time windows to identify changes in market momentum.

---

### Key Concepts

- **Short Window**  
  A moving average covering a small number of periods (e.g., **20 days**).  
  It reacts quickly to price changes.

- **Long Window**  
  A moving average covering a larger number of periods (e.g., **50 or 100 days**).  
  It represents the long-term trend.

- **Signal Generation**
  - **Buy (Golden Cross)**:  
    When the short moving average crosses **above** the long moving average.
  - **Sell (Death Cross)**:  
    When the short moving average crosses **below** the long moving average.

---

### Code Implementation (Python)

```python
def generate_signals(self, klines):
    # Convert raw data to a DataFrame
    df = pd.DataFrame(klines, columns=[
        'timestamp', 'open', 'high', 'low', 'close', ...
    ])
    df['close'] = pd.to_numeric(df['close'])

    # Calculate moving averages
    df['short_mavg'] = df['close'].rolling(
        window=self.short_window, min_periods=1
    ).mean()
    df['long_mavg'] = df['close'].rolling(
        window=self.long_window, min_periods=1
    ).mean()

    # Create signals: 1 if short > long, else 0
    df['signal'] = 0
    df.loc[self.short_window:, 'signal'] = (
        df['short_mavg'] > df['long_mavg']
    ).astype(int)

    # Calculate positions (change in signal)
    # +1 = Buy, -1 = Sell
    df['positions'] = df['signal'].diff()

    return df
```

## 2.RSI Strategy (Relative Strength Index)

The **RSI Strategy** is a **momentum-based oscillator strategy** used to detect **overbought** and **oversold** market conditions.  
It evaluates the **speed and magnitude of recent price movements** to anticipate potential trend reversals.

---

## Overview

- **Indicator Type:** Momentum Oscillator  
- **Typical Use Case:** Mean reversion and short-term market timing  
- **Data Source:** Klines (candlestick close prices)

---

## Key Concepts

### RSI Period
The number of periods used to compute the RSI value.  
- Standard value: **14**
- Shorter periods → more sensitive (more signals, more noise)
- Longer periods → smoother (fewer signals)

---

### Overbought Zone (RSI > 70)
- Indicates that price has risen too quickly
- Asset may be **overvalued**
- Generates a **Sell signal**

---

### Oversold Zone (RSI < 30)
- Indicates that price has fallen too quickly
- Asset may be **undervalued**
- Generates a **Buy signal**

---

## Mathematical Intuition

1. Compute price changes between consecutive closes
2. Separate **gains** and **losses**
3. Compute rolling averages of gains and losses
4. **Compute Relative Strength (RS)**  

   RS = Average Gain / Average Loss

5. **Convert RS into RSI**  

   RSI = 100 − (100 / (1 + RS))


---

## Code Implementation (Python)

```python
def generate_signals(self, klines):
    # Convert raw data to DataFrame
    df = pd.DataFrame(klines, columns=[
        'timestamp', 'open', 'high', 'low', 'close', ...
    ])
    df['close'] = pd.to_numeric(df['close'])

    # Calculate price changes
    delta = df['close'].diff()

    # Separate gains and losses
    gain = (delta.where(delta > 0, 0)).rolling(
        window=self.rsi_period
    ).mean()
    loss = (-delta.where(delta < 0, 0)).rolling(
        window=self.rsi_period
    ).mean()

    # Compute RSI
    rs = gain / loss
    df['rsi'] = 100 - (100 / (1 + rs))

    # Generate trading signals
    df['signal'] = 0
    df.loc[df['rsi'] > self.rsi_overbought, 'signal'] = -1  # Sell
    df.loc[df['rsi'] < self.rsi_oversold, 'signal'] = 1    # Buy

    # Track position changes
    df['positions'] = df['signal'].diff()

    return df


#  Bollinger Bands Strategy

##  Overview

The **Bollinger Bands Strategy** is a well-known technical analysis strategy designed to identify potential overbought and oversold market conditions by analyzing price volatility.  
It relies on statistical measures (moving average and standard deviation) to dynamically adapt to market conditions.

This strategy is implemented in the `strategy.py` file and integrates seamlessly into the existing strategy architecture of the **Crypto-Currency-Ticker** project.

It can be selected via the command-line interface using the `--strategy bb` option.

---

##  How It Works

Bollinger Bands are composed of three lines:

- **Middle Band**  
  A Simple Moving Average (SMA) of the closing price over a fixed window.

- **Upper Band**  
  The middle band plus a multiple of the standard deviation.

- **Lower Band**  
  The middle band minus the same multiple of the standard deviation.

These bands automatically expand and contract depending on market volatility.

---

##  Trading Logic

This strategy generates trading signals based on the relationship between the closing price and the Bollinger Bands:

### 🟢 Buy Signal (`signal = 1`)
- Triggered when the closing price falls **below the lower band**
- Interpreted as a potential **oversold** condition

### 🔴 Sell Signal (`signal = -1`)
- Triggered when the closing price rises **above the upper band**
- Interpreted as a potential **overbought** condition

The strategy does not predict market direction but instead reacts to statistically significant deviations from the mean price.

---

##  Implementation

The Bollinger Bands Strategy is implemented by extending the abstract `TradingStrategy` class:

```python
class BollingerBandsStrategy(TradingStrategy):
    def __init__(self, window=20, num_std=2):
        self.window = window
        self.num_std = num_std

    def generate_signals(self, klines):
        logger.info("Generating trading signals for Bollinger Bands Strategy")

        df = pd.DataFrame(
            klines,
            columns=[
                'timestamp', 'open', 'high', 'low', 'close', 'volume',
                'close_time', 'quote_asset_volume', 'number_of_trades',
                'taker_buy_base_asset_volume', 'taker_buy_quote_asset_volume',
                'ignore'
            ]
        )

        df['close'] = pd.to_numeric(df['close'])

        # Bollinger Bands calculation
        df['middle_band'] = df['close'].rolling(window=self.window).mean()
        df['std'] = df['close'].rolling(window=self.window).std()
        df['upper_band'] = df['middle_band'] + self.num_std * df['std']
        df['lower_band'] = df['middle_band'] - self.num_std * df['std']

        # Signals
        df['signal'] = 0
        df.loc[df['close'] < df['lower_band'], 'signal'] = 1   # Buy
        df.loc[df['close'] > df['upper_band'], 'signal'] = -1  # Sell

        df['positions'] = df['signal'].diff()

        return df
```

##  Strategy Parameters

The Bollinger Bands Strategy relies on two configurable parameters that control its sensitivity to price movements and volatility.

| Parameter | Description | Default |
|----------|-------------|---------|
| `window` | Number of periods used to compute the moving average and standard deviation | `20` |
| `num_std` | Number of standard deviations used to calculate the upper and lower bands | `2` |

- A **smaller window** makes the bands react faster to price changes but may generate more false signals.
- A **larger window** smooths the bands but may delay signals.
- Increasing `num_std` reduces the number of signals by widening the bands.
- Decreasing `num_std` increases sensitivity but may lead to overtrading.

These parameters can be adjusted depending on market conditions and the desired risk profile.

---

##  Integration in the Project

The Bollinger Bands Strategy is registered in the strategy registry located in `main.py`.  
This registry allows the trading engine to dynamically load strategies at runtime without modifying the core backtesting logic.

```python
"bb": {
    "name": "Bollinger Bands Strategy",
    "class": BollingerBandsStrategy,
    "params": {
        "window": 20,
        "num_std": 2,
    },
}
```

## Running the Strategy

The Bollinger Bands Strategy can be executed in backtest mode using the following command:
```bash
python main.py --strategy bb --mode backtest
```

The project also provides an option to control how timestamps are displayed in trade logs:
```bash
python main.py --strategy bb --mode backtest --time-format human
```

Available timestamp formats:
- `unix` — Unix timestamp in milliseconds (default)
- `human `— Human-readable UTC datetime

This feature improves log readability while maintaining compatibility with automated tools.

---

## Example Output

When running the strategy with human-readable timestamps enabled, trade logs may look like the following:

```text
Buying at 90520.54 on 2026-01-04 16:00:00 UTC
Selling at 91399.99 on 2026-01-04 17:20:00 UTC
```

Each trade corresponds to a signal change detected by the strategy based on the relationship between the closing price and the Bollinger Bands.

---

## Notes & Limitations

* Bollinger Bands are generally more effective in sideways or range-bound markets
* In strong trending markets, the price may remain outside the bands for extended periods
* The strategy does not include:
* * Stop-loss mechanisms
* * Take-profit levels
* * Position sizing logic
As a result, this strategy should be considered a signal generator rather than a complete trading system.
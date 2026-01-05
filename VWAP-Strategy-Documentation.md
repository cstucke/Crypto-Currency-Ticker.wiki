# VWAP Strategy Documentation

**Author:** Charlie Stucke  
**Branch:** charlie  

---

## Table of Contents
- [Overview](#overview)
- [Quick Start](#quick-start)
- [API Reference](#api-reference)
- [Performance and Limitations](#performance-results)

---

## Overview

### What is (Rolling) VWAP?

VWAP is calculated as:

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


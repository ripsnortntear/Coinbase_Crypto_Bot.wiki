# 📈 Trading Strategies & Algorithmic Mechanics

Coinbase Crypto Bot includes multiple trading engines designed for automated high-frequency trading (HFT), Dollar-Cost Averaging (DCA), and range-bound volatility harvesting.

---

## 1. 🛡️ The Coinbase Fee Shield (Anti-Loss Protection)

### The Problem
Coinbase Advanced Trade charges standard taker fees:
* **Taker Fee (Entry):** ~0.60% to 0.90%
* **Taker Fee (Exit):** ~0.60% to 0.90%
* **Round-Trip Fee:** **1.20% – 1.80%**

Traditional trading bots often execute 0.5% or 1.0% scalp cycles. On Coinbase, this results in **fee-induced capital bleed** where a bot wins trades on paper while losing actual dollar equity.

### The Solution: Minimum Take-Profit Guard
The trading engine enforces a strict mathematical fee shield:
* **Enforced Minimum Take-Profit:** **2.00%** on all automated cycles.
* **Taker Cost Offset:** Guarantees every completed cycle clears the entry taker fee, exit taker fee, and price slippage, netting positive yield.
* **UI Lock:** Configurations with take-profit targets under 2.0% are rejected with an explicit fee alert.

---

## 2. ⚖️ Auto-Capital Absorption & Dynamic Sizing

Instead of requiring fixed dollar amounts that cause orders to fail when account balance fluctuates, the bot calculates order sizes dynamically based on live account equity:

* **Base Order:** Dynamically sized to **25%** of available USD/USDC balance.
* **Safety Orders:** Scaled to **20%** of available balance per safety step.
* **Real-Time Sizing Badges:** The UI displays live badges (e.g., `⚡ Auto-Calculated: 25% of USD balance`) while keeping the underlying input fields protected from stale fixed entries.

---

## 3. 📉 Dollar-Cost Averaging (DCA) Strategy

The DCA strategy accumulates positions as price drops, lowering the average entry price and allowing the position to exit profitably on the first minor rebound:

1. **Cycle Start:** Checks RSI / Bollinger criteria (or triggers immediately if configured). Places a Base Order.
2. **Safety Orders:** If price drops by the configured **Price Deviation** (e.g., 1.5%), the engine places Safety Order 1.
3. **Volume Scale:** Subsequent safety orders can be stepped up (e.g., multiplier of 1.2x) to heavily weigh down the average entry cost.
4. **Take-Profit Re-calculation:** With every filled safety order, the breakeven price drops, and the Take-Profit limit order is dynamically recalculated and adjusted downwards.
5. **Cycle Completion:** As soon as price reaches `Average Entry + Take Profit %`, the entire position is closed, capital is freed, and the bot begins the next cycle.

---

## 4. 📊 Grid Trading Strategy

Engineered for sideways / consolidation markets:
* **Price Range:** Set Upper and Lower price boundaries (e.g., BTC between $85,000 and $95,000).
* **Grid Density:** Splits the range into $N$ equal price intervals.
* **Execution:** Buys lower grid lines and places immediate sell orders at the grid line above. As price oscillates, profits are locked in continuously without directional exposure.

---

## 5. ⚡ Momentum & Bollinger Bands

* **Bollinger Bands:** Identifies oversold deviations when candles pierce the lower 2.0-sigma band, triggering mean-reversion entries.
* **Momentum:** Filters trade signals using MACD histogram crossovers and RSI divergences to avoid entering falling knife downtrends.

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
* **Price Range & Bounds Guard:** Set Upper and Lower price boundaries with at least `grids >= 2` (validated on initialization to prevent division-by-zero intervals).
* **Grid Density:** Splits the range into $N$ equal price intervals.
* **Execution:** Buys lower grid lines and places immediate sell orders at the grid line above. As price oscillates, profits are locked in continuously without directional exposure.

---

## 5. ⚡ Momentum (`momentum_rsi`) & Bollinger Bands (`bollinger`)

* **Bollinger Bands (`Period: 20, StdDev: 2` on `1h`):** Identifies oversold deviations when candles pierce the lower band, triggering mean-reversion entries and exiting at the middle band when the **2.0% Fee Shield** target is cleared.
* **Momentum RSI (`Period: 14`, Oversold `30`, Overbought `70` on `1h`):** Enters on oversold RSI rebounds (`prevRsi <= 30 && curRsi > prevRsi`) and exits on overbought / Take-Profit or Stop-Loss.
* **Restart Position Hydration (`hydratePositionFromDb()`):** Both strategies (plus `CustomRuleStrategy`) reconstruct open position size and weighted average entry price from SQLite `trades` on startup and ticks so service restarts never cause duplicate re-buys.
* **60-Minute Post-Stop-Loss Cooldown:** After a stop-loss sell executes, new buy entries are paused for 60 minutes (`lastStopLossTime`) to prevent immediate whipsaw re-entries into a falling candle.
* **Fee-Adjusted Net PnL:** Realized PnL deducts round-trip exchange fees (`0.9%` taker / `0.4%` maker) rather than recording gross price spread.
* **Universal Pre-Flight Cash Guard:** `BaseStrategy.placeOrder()` and strategy entry paths verify free USD/USDC (`hasSufficientCash()`) before sending buy orders to Coinbase, with a 5-minute cooldown if cash is below order size.

---

## 6. 🎯 Trailing Take-Profit (`trailingTakeProfitPercentage`)

Instead of exiting flat at `+2.0%` during a breakout, `DcaStrategy` supports **Trailing Take-Profit**:
1. Once price crosses `takeProfitPercentage` (e.g., `+2.5%`), the trailing high-water mark (`peakPrice`) arms automatically.
2. As price climbs, `peakPrice` ratchets upward.
3. A sell only triggers when price pulls back by `trailingTakeProfitPercentage` (e.g., `0.35%`) from the peak — clamped at the Fee Shield floor so profits are never surrendered below `+2.0%`.

---

## 7. ⚖️ Portfolio Rebalancing & 📊 Continuous Market Making

* **Portfolio Rebalancer (`rebalance`):** Monitors live portfolio weights against target percentages (e.g., `40% BTC / 40% ETH / 20% USD`) and places Maker-First rebalance sells/buys whenever drift exceeds `driftThresholdPct`.
* **Continuous Market Maker (`market_maker`):** Quotes simultaneous `limit` bid and ask orders around mid-price (`spreadPct >= 1.0%` to clear maker fees) with automatic inventory skew and stale-quote cancellation.

---

## 8. 🧪 Historical Backtester & ⚡ Auto-Optimizer (Hyperopt)

* **Zero-Look-Ahead Backtester (`POST /api/bots/backtest`):** Replays historical Coinbase/Kraken candles through `dca`, `bollinger`, `momentum_rsi`, or `grid` using realistic Maker (`0.40%`) or Taker (`0.90%`) fees and reports Net PnL, Win Rate, Max Drawdown, Sharpe Ratio, and Total Fees.
* **Auto-Optimizer (`POST /api/bots/optimize`):** Sweeps 36 combinations of `takeProfitPercentage`, `trailingTakeProfitPercentage`, and `priceDropPercentage` in a single pass and ranks the top 5 configurations.

---

## 9. 🎨 Visual Strategy Canvas & 🔌 Writing Custom Strategy Plugins

* **Visual Strategy Canvas (`custom_rule`):** Build `AND / OR` condition chains (`RSI`, `ML_PROB`, `PRICE`, `BB_LOWER`, `BB_UPPER`) directly in the **🎨 Canvas** modal without writing code.
* **Local Hot-Swappable Plugins (`dist/engine/strategies/plugins/`):** There is no external plugin store — `StrategyPluginLoader` is a local extension hook so you can write your own `BaseStrategy` subclasses in CommonJS `.js`, drop them into `dist/engine/strategies/plugins/`, and hot-load them with `POST /api/bots/plugins/reload` without restarting the daemon.

### Example: Custom EMA Crossover Plugin (`dist/engine/strategies/plugins/ema-cross.js`)

```js
const { BaseStrategy } = require("../base-strategy");

// Name used as `strategy_type` when creating a bot
exports.strategyName = "ema_cross";

exports.default = class EmaCrossStrategy extends BaseStrategy {
  constructor(bot, account, exchangeManager) {
    super(bot, account, exchangeManager);
    const cfg = JSON.parse(bot.config_json || "{}");
    this.orderAmountUsd = Number(cfg.orderAmount || 10);
    this.takeProfitPct = Math.max(2.0, Number(cfg.takeProfitPercentage || 2.5));
    this.stopLossPct = Number(cfg.stopLossPercentage || 6.0);
    this.inPosition = false;
    this.entryPrice = 0;
    this.isPlacingOrder = false;
  }

  async initialize() {
    const pos = this.hydratePositionFromDb();
    this.inPosition = pos.inPosition;
    this.entryPrice = pos.entryPrice;
    this.log("info", `EMA Cross plugin ready (TP +${this.takeProfitPct}%)`);
  }

  async onTick(ticker) {
    if (this.isPlacingOrder) return;
    const pos = this.hydratePositionFromDb();
    this.inPosition = pos.inPosition;
    this.entryPrice = pos.entryPrice;
    if (!this.inPosition || this.entryPrice <= 0) return;

    const pnlPct = ((ticker.last - this.entryPrice) / this.entryPrice) * 100;
    if (pnlPct >= this.takeProfitPct || pnlPct <= -this.stopLossPct) {
      this.isPlacingOrder = true;
      try {
        const base = this.bot.symbol.split("/")[0];
        const bals = await this.exchangeManager.fetchBalances(this.account, true);
        const qty = Math.floor(Number(bals[base]?.free || 0) * 0.995 * 1e5) / 1e5;
        if (qty * ticker.last >= 1.0) {
          await this.placeOrder("sell", "market", ticker.last, qty, pnlPct > 0);
        }
      } finally {
        this.isPlacingOrder = false;
      }
    }
  }

  async onCandle(candles) {
    if (this.isPlacingOrder || this.inPosition || candles.length < 25) return;
    const closes = candles.map((c) => c.close);
    const ema = (arr, n) => {
      const k = 2 / (n + 1);
      return arr.reduce((prev, cur, i) => (i === 0 ? cur : cur * k + prev * (1 - k)));
    };
    const fast = ema(closes.slice(-9), 9);
    const slow = ema(closes.slice(-21), 21);
    const price = closes[closes.length - 1];

    if (fast > slow && this.canEnterBuy().allowed) {
      const cash = await this.hasSufficientCash(this.orderAmountUsd);
      if (!cash.ok) return;
      this.isPlacingOrder = true;
      try {
        const qty = Number((this.orderAmountUsd / price).toFixed(5));
        await this.placeOrder("buy", "market", price, qty, true);
      } finally {
        this.isPlacingOrder = false;
      }
    }
  }
};
```

Reload plugins live without restarting:
```bash
curl -X POST http://127.0.0.1:29600/api/bots/plugins/reload
```

---

## 10. 🤖 Daily 24h Hyperopt Fleet Auto-Rotator (`src/engine/daily-rotator.ts`)

Every 24 hours (or on-demand via **📊 Status → 🤖 Run Daily Hyperopt Rotation Now** / `POST /api/bots/auto-rotate/run`):
1. **Top 13 Liquid Market Sweep:** Dynamically pulls the 13 most liquid non-stablecoin `/USD` markets on Coinbase and runs **Hyperopt** (`300 × 1h` candles, `$1,000` capital, `Maker-First` fees) across `dca`, `bollinger`, and `momentum_rsi`.
2. **Winner Selection & Live Reload:** Ranks by Sharpe, Return %, and Drawdown, selecting up to the top 2 profitable markets (`returnPct > 0`). Existing active winning bots are restarted (`stopBot` → `startBot`) when updated so new parameters take effect immediately.
3. **Strict Open-Trade Protection & Post-Close Re-Evaluation (`hasBotOpenPosition`):**
   * Before removing any non-winning bot, the rotator checks **all three** sources: open DB `orders` (`open`/`pending`), open DB `trades` net buy quantity after the latest sell, and total exchange balance (`free + used`) `>= $1.00` (with a conservative fail-safe if ticker lookup fails while holding coins).
   * Flat non-winning bots are stopped and removed cleanly with their associated orders/trades.
   * Any non-winning bot with an open trade or order is **never destroyed** — it is kept active and queued in `pendingRotationBotIds` (logged under `Kept Open [...]`).
   * The instant its sell order fills, `DailyRotator.onBotClosedPosition()` fires (retrying after 5s if a sweep is already in progress) to re-evaluate the fleet and rotate the freed cash into the current top Hyperopt winner.

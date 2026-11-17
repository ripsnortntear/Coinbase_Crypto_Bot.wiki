# 🔒 Architecture & Security

The Coinbase Crypto Bot is engineered with defense-in-depth principles to ensure cryptographic safety for financial credentials, network isolation, and process resilience.

---

## 🛡️ 1. Cryptographic Key Storage: AES-256-GCM

API secrets and private keys from Coinbase Developer Platform are never stored in plaintext:

* **Algorithm:** AES-256-GCM (Authenticated Galois/Counter Mode).
* **Key Derivation:** A cryptographically random 256-bit (64-hex-character) master key generated in `.env` (`ENCRYPTION_KEY`).
* **Initialization Vector (IV):** A unique, non-repeating 12-byte IV is generated for every individual encryption operation.
* **Integrity Tag:** A 16-byte authentication tag guarantees that encrypted secrets cannot be tampered with in storage without failing decryption.

---

## 🔑 2. Administrative Authentication: Scrypt

* **Algorithm:** Node.js native `crypto.scrypt` key derivation function.
* **Salt:** High-entropy 16-byte random salt generated per user.
* **Resistance:** Computationally and memory-hard against GPU and ASIC rainbow-table attacks.
* **Session Management:** Ephemeral HTTP-only signed session cookies with 7-day expiration.

---

## 🌐 3. Network & Transport Isolation

* **Localhost Default:** The bot binds by default to `127.0.0.1`, preventing unintended public exposure without an intentional reverse proxy or firewall configuration.
* **WebSocket Heartbeats:** Periodic ping/pong health packets detect severed network connections (e.g. laptop sleep or network change) within 30 seconds and automatically reconnect.
* **Coinbase Rate-Limiting:** Order dispatch queues respect Coinbase Advanced Trade request rate limits to prevent temporary IP bans.

---

## ⚙️ 4. Subprocess & Daemon Resilience

* **Graceful Termination (SIGTERM):** Intercepts shutdown signals, pauses active strategy loops, flushes database write-ahead logs, and closes WebSocket connections cleanly.
* **Crash Recovery:** When managed under `systemd` (`Restart=always`) or Docker (`restart: unless-stopped`), unexpected process exits are immediately restarted and resume saved state from `data/trading.db`.

---

## 🛡️ 5. Live Trading Risk Guards & Continuous ML (v1.1.0)

* **Market-Regime Guard (`src/engine/regime-guard.ts`):** Polls the free Crypto Fear & Greed Index (`alternative.me`) and `BTC/USD` 1h/24h volatility every 5 minutes (`BULL`, `NEUTRAL`, `CAUTION`, `CRASH_RISK`). Automatically blocks *new* buy entries during `CRASH_RISK` while allowing active Take-Profit exits.
* **Continuous ML Retraining (`src/engine/ml-predictor.ts`):** Trains an online Logistic Regression classifier every 15 minutes on rolling RSI, returns, Bollinger position, and volume ratio with a 20% validation split. Optional entry gate via `ml_filter_enabled`.
* **Global 24h Drawdown Circuit Breaker:** Checks 24-hour realized PnL every 30s against `max_daily_loss_usd` and trips `circuit_breaker_tripped` to halt new buys if breached.
* **Per-Coin Exposure Caps:** `BaseStrategy.checkExposureCap()` enforces `max_coin_exposure_pct` (default `50%`) before opening new buy positions.
* **Hybrid Maker-First Execution:** Attempts `postOnly` limit orders at top-of-book (`0.40%` maker fee) for 8 seconds before falling back to `market` orders.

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

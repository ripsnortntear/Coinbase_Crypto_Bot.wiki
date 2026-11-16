# ⚡ Coinbase Crypto Bot Official Wiki

Welcome to the official documentation and technical wiki for the **Coinbase Crypto Bot** — an autonomous, high-performance, fee-shielded cryptocurrency Dollar-Cost Averaging (DCA) and Grid algorithmic trading terminal engineered for **Coinbase Advanced Trade**.

---

## 📖 Table of Contents

| Section | Description |
| :--- | :--- |
| **[🐧 Linux & Raspberry Pi Setup](Getting-Started-Linux)** | Installation on Ubuntu, Debian, Alpine, Fedora, Arch, Raspberry Pi, Docker, and non-root environments. |
| **[🪟 Windows Setup Guide](Getting-Started-Windows)** | Zero-compiler native setup for Windows 10, 11, and Windows Server via `setup.bat`. |
| **[🔑 Coinbase API Integration](Coinbase-API-Setup)** | Step-by-step instructions for Coinbase Cloud Developer Platform (CDP) API keys and `cdp_api_key.json` one-click import. |
| **[📈 Trading Strategies & Algorithms](Trading-Strategies-&-Algorithms)** | In-depth breakdown of DCA, Grid, Bollinger Bands, Momentum, and the 2.0% Coinbase Fee Shield. |
| **[🌐 Reverse Proxy Configuration](Reverse-Proxy-Setup)** | Production deployment behind Apache 2.4 (`mod_proxy_wstunnel`) or Nginx with WebSocket support. |
| **[🗄️ Database & State Management](Database-&-State-Management)** | Embedded SQLite architecture using Node.js native `node:sqlite`, backups, and zero-DB overhead. |
| **[🔒 Architecture & Security](Architecture-&-Security)** | Scrypt authentication, AES-256-GCM encrypted secrets, and network isolation. |
| **[❓ Troubleshooting & FAQ](Troubleshooting-&-FAQ)** | Diagnostic commands, error codes, and common operational solutions. |

---

## 🌟 Core Architectural Principles

```mermaid
flowchart TD
    UI["Operations Terminal / Web UI"] <-->|"HTTP REST & WS"| SVR["Embedded Express 5 & WS Server"]
    SVR <--> DB[("Embedded SQLite<br/>data/trading.db")]
    SVR <--> RUNNER["BotRunner Engine"]
    RUNNER <--> STRAT["Trading Strategies<br/>DCA • Grid • Fee Shield"]
    RUNNER <--> CCXT["CCXT Unified Layer"]
    CCXT <-->|"CDP REST & WS"| CB["Coinbase Advanced Trade"]
```

1. **100% Self-Contained:** Zero external databases required. Uses Node.js 22 built-in `node:sqlite`.
2. **Zero Native C++ Compilation:** Pure TypeScript/JavaScript. No `gcc`, `g++`, `make`, `python`, or `node-gyp` needed on any platform.
3. **Cross-Platform Parity:** Full feature equivalence across Linux (Debian, Ubuntu, Alpine, Arch, Fedora, Raspberry Pi) and Windows (10/11/Server).
4. **Capital & Fee Hardening:** Built-in defenses against Coinbase taker fees (1.80% round-trip) and automatic capital absorption based on available equity.

---

## 🤝 Community & Project Links

* **Repository:** [https://github.com/ripsnortntear/Coinbase_Crypto_Bot](https://github.com/ripsnortntear/Coinbase_Crypto_Bot)
* **Contributors:** [See Contributors & Credits](https://github.com/ripsnortntear/Coinbase_Crypto_Bot/blob/main/CONTRIBUTORS.md)
* **Issue Tracker:** [Report a Bug or Request a Feature](https://github.com/ripsnortntear/Coinbase_Crypto_Bot/issues)

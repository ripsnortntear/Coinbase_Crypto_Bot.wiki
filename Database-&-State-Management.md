# 🗄️ Database & State Management

The Coinbase Crypto Bot utilizes an embedded **SQLite** architecture powered natively by Node.js 22's built-in **`node:sqlite`** module.

---

## 🌟 Why Embedded SQLite?

| Feature | External Databases (MySQL/PostgreSQL) | Coinbase Crypto Bot (node:sqlite) |
| :--- | :--- | :--- |
| **Prerequisites** | MariaDB, Docker, or external server | **Zero external packages** |
| **Native Compilation** | Often requires `node-gyp`, Python, C++ | **Built into Node.js binary** |
| **Resource Usage** | 300 MB - 1 GB+ RAM overhead | **< 5 MB RAM overhead** |
| **Backups** | `mysqldump`, complex restore | **Single file copy (`data/trading.db`)** |
| **Portability** | Hard to move between machines | **Copy folder and run anywhere** |

---

## 📁 File Structure

All persistent data is stored in the `data/` directory:

```text
Coinbase_Crypto_Bot/
└── data/
    ├── trading.db       <-- Main SQLite database file
    ├── trading.db-wal   <-- Write-Ahead Log (active transactions)
    ├── trading.db-shm   <-- Shared-memory index for WAL
    ├── app.log          <-- Daemon execution and error log
    └── bot.pid          <-- Process ID file
```

---

## 📊 Database Schema

* **`users`:** Stores administrative accounts, salted password hashes (`scrypt`), and access roles.
* **`sessions`:** Tracks active dashboard sessions with cryptographic expiry.
* **`exchanges`:** Stores configured exchange instances (Coinbase CDP) with AES-256-GCM encrypted API keys and private keys.
* **`bots`:** Bot operational parameters (pair, strategy, base/safety sizing, price deviation, take profit %).
* **`orders`:** Complete log of live orders placed on Coinbase Advanced Trade (order ID, price, amount, status).
* **`trades`:** Realized trade history, PnL calculations, and fees paid.

---

## 💾 Backing Up & Restoring Your Data

Because the database is a self-contained file, backing up or migrating to a new machine is instantaneous:

### Backup
```bash
# Safely copy the SQLite database
cp data/trading.db data/trading.db.backup_$(date +%Y%m%d)
```

### Restore / Machine Migration
Simply copy `data/trading.db` and your `.env` file to the new machine!
```bash
cp /path/to/backup/trading.db Coinbase_Crypto_Bot/data/trading.db
cp /path/to/backup/.env Coinbase_Crypto_Bot/.env
```
Run `npm run start` or `./start.sh` and your entire configuration, trade history, and active bots resume immediately.

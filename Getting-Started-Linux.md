# 🐧 Getting Started on Linux & Raspberry Pi

This guide details installation, process management, and operational workflows for Linux distributions (Debian, Ubuntu, Kali, Raspberry Pi OS, Alpine, Fedora, Arch) and containerized setups.

---

## ⚡ Quickstart: The Universal Setup Wizard

Clone the repository and run `setup.sh`:

```bash
git clone https://github.com/ripsnortntear/Coinbase_Crypto_Bot.git
cd Coinbase_Crypto_Bot
chmod +x setup.sh
./setup.sh
```

### What the Wizard Does Automatically:
1. **Architecture & Environment Detection:** Identifies system architecture (`x86_64`, `aarch64`/ARM64, or `armv7l`) and distribution package manager (`apt`, `apk`, `dnf`, `pacman`, `zypper`).
2. **Runtime Verification:** Checks for Node.js >= 22. If missing, it installs it via package manager or extracts an official portable Node.js runtime into `runtime/node/` (works without root/sudo!).
3. **Cryptographic Key Generation:** Creates high-entropy AES-256-GCM encryption secrets and session signing keys in `.env`.
4. **Interactive Setup Prompts:**
   * **Domain / FQDN:** Set your target domain or accept `localhost`.
   * **Port:** Choose HTTP port (default `29600`).
   * **Base Path:** Set `/` or a subpath like `/crypto`.
   * **Admin Credentials:** Create your master dashboard username and password. Press `[ENTER]` for an auto-generated password.
   * **Coinbase CDP Keys:** Import keys via `cdp_api_key.json` or enter manually (or skip to add in the UI).
5. **Compilation & Database Initialization:** Compiles TypeScript to `dist/` and runs SQLite migration for `data/trading.db`.
6. **Init System Integration:** Configures `systemd` or `openrc` if available, or configures standalone control scripts.

---

## 🕹️ Process Control

### With systemd (Ubuntu, Debian, Raspberry Pi, Fedora, Arch)
```bash
sudo systemctl status coinbase-crypto-bot
sudo systemctl restart coinbase-crypto-bot
sudo systemctl stop coinbase-crypto-bot
sudo journalctl -u coinbase-crypto-bot -f
```

### Standalone Control Scripts (No Root Required)
If running without root or on embedded systems:
```bash
./start.sh               # Starts daemon in background via nohup
./start.sh --foreground  # Runs in current terminal (ideal for tmux/screen)
./status.sh              # Checks PID, port, CPU/RAM, and tail logs
./restart.sh             # Gracefully cycles the daemon
./stop.sh                # Sends SIGTERM, falling back to SIGKILL
```

---

## 🐳 Docker Deployment

If you prefer running inside an isolated Docker container:

```bash
cp .env.example .env
# Edit .env with your admin credentials
docker compose up -d
```

View logs:
```bash
docker compose logs -f
```

Stop container:
```bash
docker compose down
```

---

## 🍓 Raspberry Pi Notes

The bot is thoroughly optimized for Raspberry Pi (Pi 3, 4, 5, and Zero 2 W):
* **Low Memory Footprint:** Consumes ~100-120 MB RAM during active multi-bot execution.
* **ARM64 Native:** Runs natively on 64-bit Raspberry Pi OS and Alpine Linux ARM64.
* **Local Persistence:** All state lives in `data/trading.db`. For SD card longevity, SQLite operates with Write-Ahead Logging (WAL) mode for minimized random I/O writes.

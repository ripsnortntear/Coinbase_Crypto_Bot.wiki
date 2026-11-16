# 🪟 Getting Started on Windows

The **Coinbase Crypto Bot** provides full native support for **Windows 10, Windows 11, and Windows Server (2016-2025)** with zero Visual Studio or C++ compiler dependencies.

---

## ⚡ Quickstart

### Step 1: Install Node.js
Download and install **[Node.js 22 LTS](https://nodejs.org/en/download/)** (the official `.msi` Windows installer). Ensure the option to add Node to your `PATH` is checked (default).

### Step 2: Download or Clone the Repository
Download and extract the zip archive from GitHub, or clone using Git for Windows:
```cmd
git clone https://github.com/ripsnortntear/Coinbase_Crypto_Bot.git
cd Coinbase_Crypto_Bot
```

### Step 3: Run the Setup Wizard
*(Optional)* If you downloaded `cdp_api_key.json` from Coinbase, place it directly into the `Coinbase_Crypto_Bot` folder.

Double-click **`setup.bat`** (or run `setup.bat` in Command Prompt / PowerShell):

```cmd
setup.bat
```

1. The script verifies that Node.js 22+ is present.
2. Prompts for:
   * **Listening Port** (Default: `29600`)
   * **Admin Username** (Default: `admin`)
   * **Admin Password** (Press `[ENTER]` to automatically generate a secure password)
   * **Coinbase API Key** (Auto-loads from `cdp_api_key.json` if detected)
3. Automatically generates random AES-256-GCM encryption secrets into `.env`.
4. Compiles TypeScript source (`tsc`).
5. Bootstraps embedded database `data\trading.db`.
6. Launches the bot and opens your default web browser to the dashboard!

---

## 🕹️ Windows Process Management

Dedicated Windows Batch scripts are included in the repository root:

| Script | Action |
| :--- | :--- |
| **`start.bat`** | Launches the bot in a dedicated console window. |
| **`status.bat`** | Uses `netstat` and PowerShell to display process ID, memory, and HTTP status. |
| **`stop.bat`** | Locates the listening PID and cleanly terminates the process with `taskkill`. |

---

## ⚙️ Running as a Windows Service (Optional)

If you want the bot to automatically start when Windows boots (even when logged off):

You can use [NSSM (Non-Sucking Service Manager)](https://nssm.cc/):
```cmd
nssm install CoinbaseCryptoBot "C:\Program Files\nodejs\node.exe" "C:\path\to\Coinbase_Crypto_Bot\dist\index.js"
nssm set CoinbaseCryptoBot AppDirectory "C:\path\to\Coinbase_Crypto_Bot"
nssm start CoinbaseCryptoBot
```

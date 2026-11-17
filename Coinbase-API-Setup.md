# 🔑 Coinbase Advanced Trade API Key Setup

This guide explains how to create, configure, and connect your Coinbase Cloud Developer Platform (CDP) API keys to the bot.

---

## 🛡️ Critical Security Rules

1. **NEVER enable Transfer or Withdraw:** The bot only requires **View** and **Trade** permissions. Never check boxes that allow withdrawing cryptocurrency or fiat funds.
2. **Never commit keys to Git:** The bot automatically ignores `cdp_api_key.json` and `.env` in `.gitignore`.
3. **AES-256-GCM Encryption:** Once entered, API secrets are encrypted using hardware-accelerated AES-256-GCM before storage in `data/trading.db`.

---

## 📋 Step-by-Step Instructions

### Step 1: Open Coinbase Developer Platform
1. Log into your verified Coinbase account at [https://www.coinbase.com/](https://www.coinbase.com/).
2. Navigate directly to the CDP API portal: **[https://portal.cdp.coinbase.com/api-keys/secret](https://portal.cdp.coinbase.com/api-keys/secret)**  
   *(Or click Profile Icon ➔ Settings ➔ API Keys ➔ Create API Key)*.

### Step 2: Create a New API Key
1. Click **Create API Key**.
2. **Key Name:** Enter an identifier such as `CryptoBot`.
3. **Portfolio:** Select `Default`.
4. **Permissions:**
   * ✅ **View** (Required: reading balances, open orders, and price tickers)
   * ✅ **Trade** (Required: executing orders and take-profit closes)
   * ❌ **Transfer** (Leave unchecked!)
   * ❌ **Withdraw** (Leave unchecked!)
5. Click **Create**.

### Step 3: Download & Save the Secret Key
When your key is created, Coinbase will display your credentials and prompt you to download:
* A file named **`cdp_api_key.json`**  
  *OR*
* A multi-line EC Private Key in PEM format:
  ```text
  -----BEGIN EC PRIVATE KEY-----
  MHcCAQEE...
  ...
  -----END EC PRIVATE KEY-----
  ```

---

## ⚡ Connecting Your Key to the Bot

### Option 1: Automatic One-Click Import (Easiest)
1. Download **`cdp_api_key.json`** from Coinbase.
2. Move or copy that file directly into the `Coinbase_Crypto_Bot/` directory.
3. Run `setup.sh` (Linux) or `setup.bat` (Windows).
4. The setup wizard **automatically detects and loads** the key name and secret!

### Option 2: Connect from the Web Dashboard
1. Open the operations dashboard (e.g., `http://localhost:29600`).
2. In the top navigation bar, click the orange **`COINBASE LIVE (CONNECT API KEY)`** badge or open **Settings / Exchanges**.
3. Click **+ Add Exchange**:
   * **Exchange:** `Coinbase Advanced Trade (CDP)`
   * **API Key Name:** Paste your key ID (looks like `organizations/{org_id}/apiKeys/{key_id}`)
   * **API Secret:** Paste the multi-line PEM key (starts with `-----BEGIN EC PRIVATE KEY-----`)
4. Click **Save & Test Connection**. The badge immediately turns green: **`COINBASE LIVE READY`**.

# ❓ Troubleshooting & FAQ

Answers and step-by-step diagnostic workflows for common setup and operational issues.

---

## 🔍 Diagnostic Commands

### Check System Status & Health
```bash
# In project directory:
./status.sh

# Or via curl:
curl -s http://localhost:29600/api/system/status
```

### Inspect Logs in Real Time
```bash
# Standalone setup:
tail -f data/app.log

# Systemd service:
sudo journalctl -u coinbase-crypto-bot -f -n 50
```

---

## ⚠️ Common Issues & Solutions

### 1. `EADDRINUSE: address already in use :::29600`
**Cause:** Another instance of the bot or another application is already listening on port 29600.  
**Solution:**
```bash
# Linux:
./stop.sh
sudo lsof -i :29600
sudo kill -9 <PID>

# Windows:
stop.bat
```
Alternatively, change the port in `.env` (`PORT=29601`) and run `./restart.sh`.

---

### 2. Coinbase Key: `Invalid API Key or Signature`
**Cause:** 
* Key Name was pasted incorrectly. Coinbase CDP key names look like:  
  `organizations/{org_id}/apiKeys/{key_id}`.
* Private Key formatting was mangled. The PEM key must include the headers:
  ```text
  -----BEGIN EC PRIVATE KEY-----
  ...
  -----END EC PRIVATE KEY-----
  ```
**Solution:**
Use the **`cdp_api_key.json`** file directly! Place the file in the project directory and run `setup.sh` (or `setup.bat`). It will parse and import the key with zero chance of copy-paste formatting errors.

---

### 3. WebSocket Fails to Connect Behind Nginx / Apache
**Cause:** The reverse proxy is not configured for WebSocket connection upgrades.  
**Solution:**
* **Apache:** Verify `mod_proxy_wstunnel` is enabled and the `RewriteRule` is active:
  ```bash
  sudo a2enmod proxy_wstunnel rewrite
  sudo systemctl restart apache2
  ```
* **Nginx:** Ensure `proxy_set_header Upgrade $http_upgrade;` and `proxy_set_header Connection "upgrade";` are included in your `location /` block.

---

### 4. `node:sqlite is an experimental feature` Warning
**Message:**
```text
(node:xxxx) ExperimentalWarning: SQLite is an experimental feature and might change at any time
```
**Explanation:** This is a standard benign informational notice emitted by Node.js 22 when using the built-in `node:sqlite` engine. It does not affect functionality or stability in any way.

---

### 5. Order Rejection: `INSUFFICIENT_FUNDS`
**Cause:** The account has less free USD or USDC than the strategy's buy order size.  
**Solution:** `BaseStrategy.placeOrder()` and strategy entry paths (`DCA`, `Bollinger`, `Momentum`) now run a pre-flight `hasSufficientCash()` check against free USD/USDC before sending buy orders to Coinbase, pausing with a 5-minute cooldown instead of spamming rejections. Ensure your Coinbase account has sufficient free USD/USDC for your configured order sizes.

---

### 6. Clearing Engine Logs
Use the **Clear Engine Logs** button in the **Engine Logs** tab (backed by `DELETE /api/system/logs`), or **Refresh Logs** to reload the latest entries.

# 🌐 Reverse Proxy Setup: Apache & Nginx

The Coinbase Crypto Bot features a high-performance built-in Express 5 and WebSocket server on port `29600`. While you can access it directly, running it behind Apache or Nginx is recommended for public domain names, custom SSL/TLS certificates, and port 80/443 consolidation.

---

## 🅰️ Option 1: Apache 2.4 Configuration

Apache requires `mod_proxy` and `mod_proxy_wstunnel` to forward HTTP requests and live WebSocket telemetry (`/ws`).

### 1. Enable Required Apache Modules
```bash
sudo a2enmod proxy proxy_http proxy_wstunnel rewrite headers
sudo systemctl restart apache2
```

### 2. Dedicated VirtualHost (Subdomain, e.g. `crypto.yourdomain.com`)
Create `/etc/apache2/sites-available/crypto-bot.conf`:
```apache
<VirtualHost *:80>
    ServerName crypto.yourdomain.com

    ProxyPreserveHost On
    ProxyRequests Off

    # Forward WebSocket upgrades (/ws) to the trading engine
    RewriteEngine On
    RewriteCond %{HTTP:Upgrade} websocket [NC]
    RewriteCond %{HTTP:Connection} upgrade [NC]
    RewriteRule ^/?(.*) "ws://127.0.0.1:29600/$1" [P,L]

    # Forward standard HTTP requests and UI assets
    ProxyPass / http://127.0.0.1:29600/
    ProxyPassReverse / http://127.0.0.1:29600/

    # Security header hygiene
    RequestHeader set X-Forwarded-Proto "http"
</VirtualHost>
```

### 3. Subpath Setup (e.g. `https://yourdomain.com/crypto`)
If proxying under an existing website's subpath, place this block inside your existing `<VirtualHost>`:
```apache
ProxyPreserveHost On

# Forward WebSocket connections under /crypto/
RewriteEngine On
RewriteCond %{HTTP:Upgrade} websocket [NC]
RewriteCond %{HTTP:Connection} upgrade [NC]
RewriteRule ^/crypto/(.*) "ws://127.0.0.1:29600/$1" [P,L]

# Forward HTTP traffic
ProxyPass /crypto/ http://127.0.0.1:29600/
ProxyPassReverse /crypto/ http://127.0.0.1:29600/
```

### 4. Enable Site & SSL
```bash
sudo a2ensite crypto-bot.conf
sudo systemctl reload apache2
sudo certbot --apache -d crypto.yourdomain.com
```

---

## 🟩 Option 2: Nginx Configuration

Create `/etc/nginx/sites-available/crypto-bot`:

```nginx
server {
    listen 80;
    server_name crypto.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:29600;
        proxy_http_version 1.1;

        # WebSocket support
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Request headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable and reload Nginx:
```bash
sudo ln -s /etc/nginx/sites-available/crypto-bot /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d crypto.yourdomain.com
```

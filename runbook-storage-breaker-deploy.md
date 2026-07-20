# Runbook: storage-breaker — systemd Service & nginx Reverse Proxy

**Host:** `ip-172-31-10-241` (EC2, ap-southeast-1, public IP `18.141.72.250`)
**App:** `storage-breaker` (uvicorn/FastAPI, `app:app`)
**App path:** `/opt/storage-breaker` (venv at `.venv`)
**Listens:** `127.0.0.1:3000` (local only), fronted by nginx on port 80

---

## 1. Create the systemd service

Create the unit file:

```bash
sudo vim /etc/systemd/system/storage-breaker.service
```

```ini
[Unit]
Description=storage-breaker uvicorn service
After=network.target

[Service]
Type=simple
User=ubuntu
Group=ubuntu
WorkingDirectory=/opt/storage-breaker
ExecStart=/opt/storage-breaker/.venv/bin/python -m uvicorn app:app --host 127.0.0.1 --port 3000 --workers 1 --no-access-log
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Notes:
- `ExecStart` calls the venv Python directly (`.venv/bin/python -m uvicorn`),
  avoiding any broken wrapper shebang.
- `WorkingDirectory` makes `app:app` resolve to `app.py` in `/opt/storage-breaker`.
- `Restart=on-failure` brings the service back if it crashes.

## 2. Enable and start

```bash
sudo systemctl daemon-reload           # re-read unit files
sudo systemctl enable storage-breaker  # start on boot
sudo systemctl start storage-breaker   # start now
```

## 3. Verify the service

```bash
sudo systemctl status storage-breaker
```

Expected output (proof — service active and running):

```
     Loaded: loaded (/etc/systemd/system/storage-breaker.service; enabled; preset: enabled)
     Active: active (running) since Sat 2026-07-18 23:35:09 UTC; 1h 11min ago
   Main PID: 4575 (python)
      Tasks: 3 (limit: 1013)
     Memory: 334.1M (peak: 375.3M)
        CPU: 33.322s
     CGroup: /system.slice/storage-breaker.service
             └─4575 /opt/storage-breaker/.venv/bin/python -m uvicorn app:app --host 127.0.0.1 --port 3000 --workers 1 --no-access-log
Jul 18 23:35:09 ip-172-31-10-241 systemd[1]: Started storage-breaker.service - storage-breaker uvicorn service.
Jul 18 23:35:10 ip-172-31-10-241 python[4575]: INFO:     Started server process [4575]
Jul 18 23:35:10 ip-172-31-10-241 python[4575]: INFO:     Waiting for application startup.
Jul 18 23:35:10 ip-172-31-10-241 python[4575]: INFO:     Application startup complete.
Jul 18 23:35:10 ip-172-31-10-241 python[4575]: INFO:     Uvicorn running on http://127.0.0.1:3000 (Press CTRL+C to quit)
```

Confirm it is listening on 3000:

```bash
sudo lsof -i :3000
```

```
COMMAND  PID   USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
python  4575 ubuntu    6u  IPv4  23437      0t0  TCP localhost:3000 (LISTEN)
```

Confirm the app responds:

```bash
curl -s http://127.0.0.1:3000/health
```

```
{"status":"healthy"}
```

---

## 4. Install nginx

```bash
sudo apt update
sudo apt install -y nginx
```

## 5. Configure the reverse proxy

```bash
sudo vim /etc/nginx/sites-available/storage-breaker
```

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name 18.141.72.250;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support (harmless if unused)
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 300s;
    }
}
```

## 6. Enable the site and remove the default

```bash
sudo ln -s /etc/nginx/sites-available/storage-breaker /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
```

Removing the default is required — otherwise nginx keeps serving its welcome
page instead of proxying to the app.

## 7. Test config and restart

```bash
sudo nginx -t
sudo systemctl restart nginx
```

## 8. Verify end to end

Through nginx locally:

```bash
curl -s http://127.0.0.1/health
```

```
{"status":"healthy"}
```

Through nginx via the public IP:

```bash
curl -s http://18.141.72.250/health
```

```
{"status":"healthy"}
```

---

## Operations reference

```bash
# service management
sudo systemctl restart storage-breaker     # after code changes
sudo systemctl stop storage-breaker
sudo systemctl status storage-breaker
journalctl -u storage-breaker -f           # follow app logs

# nginx
sudo nginx -t                              # always test before reload
sudo systemctl reload nginx
```

## Notes

- The app binds only to `127.0.0.1:3000` — it is not directly reachable from the
  internet; all external traffic goes through nginx on port 80.
- Ensure the EC2 security group allows inbound TCP 80 (and 443 if TLS is added later).
- Traffic is currently plain HTTP. If exposing over the internet long-term, add
  TLS (e.g. Let's Encrypt via certbot) with a real domain.

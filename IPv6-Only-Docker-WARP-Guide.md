# IPv6-Only 主機 Docker 部署終極指南 (Cloudflare WARP Proxy 方案)

本指南適用於 Google Cloud Platform (GCP)、Oracle Cloud 等 **IPv6-only** 免費方案主機。
透過 Cloudflare WARP 的 **Proxy 模式** 與 **Socat 轉發**，完美解決 Docker 拉取鏡像失敗 (ghcr.io timeout) 與容器無法監控外部 IPv4 服務的問題。

---

## 架構圖解

```mermaid
graph TD
    subgraph Host["GCP VM (IPv6 Only)"]
        Docker[Docker Daemon] -- HTTP Proxy --> Socat
        Kuma[Uptime Kuma Container] -- SOCKS5 --> Socat
        
        subgraph ProxySystem["Proxy System"]
            Socat[Socat Service] -- "0.0.0.0:4001" --> WARP_Local
            WARP_Local["127.0.0.1:4000"] 
        end
        
        WARP_Local -- "WireGuard Tunnel" --> WARP_Gateway
    end
    
    WARP_Gateway[Cloudflare WARP Endpoint]
    GitHub["GitHub / Docker Hub"]
    Target["監控目標網站"]
    
    WARP_Gateway -- IPv4 --> GitHub
    WARP_Gateway -- IPv4 --> Target
```

---

## 第一階段：安裝 Cloudflare WARP (Proxy 模式)

此模式**不會**更改系統路由表，**絕對不會**導致 SSH 斷線 (Lockout)，是伺服器環境最安全的選擇。

### 1. 安裝 WARP
```bash
# 加入 GPG Key
curl -fsSL https://pkg.cloudflareclient.com/pubkey.gpg | sudo gpg --yes --dearmor --output /usr/share/keyrings/cloudflare-warp-archive-keyring.gpg

# 加入 Repository
echo "deb [signed-by=/usr/share/keyrings/cloudflare-warp-archive-keyring.gpg] https://pkg.cloudflareclient.com/ $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/cloudflare-client.list

# 安裝
sudo apt update && sudo apt install cloudflare-warp -y
```

### 2. 配置代理模式 (關鍵)
```bash
# 啟動服務
sudo systemctl enable --now warp-svc

# 註冊裝置
warp-cli registration new

# 設定為 Proxy 模式 (預設監聽 127.0.0.1:4000)
warp-cli mode proxy

# 強制固定 Port (有些版本預設不一定是 4000)
warp-cli proxy port 4000

# 連線
warp-cli connect
```

### 3. 驗證
```bash
# 透過代理訪問 IPv4 網站
curl -x socks5://127.0.0.1:4000 -4 ifconfig.me
# 應回傳 Cloudflare 的 IPv4 位址
```

---

## 第二階段：打通 Docker 與容器連線 (Socat 轉發)(解決 Uptime Kuma 無法監控 IPv4 網站的問題)

由於 WARP 預設只監聽 `127.0.0.1`，Docker 容器無法直接連線。我們使用 `socat` 將其轉發到 `0.0.0.0:4001`。

### 1. 安裝 Socat
```bash
sudo apt update && sudo apt install socat -y
```

### 2. 建立 Systemd 服務 (開機自啟)
建立 `/etc/systemd/system/socat-proxy.service`：

```ini
[Unit]
Description=Socat Port Forwarder for Docker/WARP
After=network.target warp-svc.service

[Service]
Type=simple
# 將本機所有介面的 4001 轉發到 WARP 的 4000
ExecStart=/usr/bin/socat TCP-LISTEN:4001,fork,bind=0.0.0.0 TCP:127.0.0.1:4000
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

### 3. 啟動服務
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now socat-proxy
```

---

## 第三階段：配置 Docker Daemon (解決 Pull Image 問題)

告訴 Docker 下載鏡像時走我們的代理。

### 1. 寫入設定
建立 `/etc/systemd/system/docker.service.d/http-proxy.conf`：

```ini
[Service]
Environment="HTTP_PROXY=socks5://127.0.0.1:4000"
Environment="HTTPS_PROXY=socks5://127.0.0.1:4000"
# 重要：排除內網與私有 IP，避免內部通訊異常
Environment="NO_PROXY=localhost,127.0.0.1,::1,.local,172.16.0.0/12,192.168.0.0/16,10.0.0.0/8"
```

### 2. 重啟 Docker
```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

詳細驗證：
```bash
sudo systemctl show --property=Environment docker
```

---

## 第四階段：服務部署 (Docker Compose)

### 1. Uptime Kuma v2
*   **關鍵點 1**：不要在 environment 設全域 Proxy，會導致 WebSocket 壞掉。
*   **關鍵點 2**：需在 UI 設定代理以監控 IPv4 網站。

**`docker-compose.yml`**:
```yaml
version: '3.8'

services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    volumes:
      - uptime-kuma-data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock
    ports:
      - "3001:3001"
    restart: always
    # 讓容器能解析 host.docker.internal 指向宿主機
    extra_hosts:
      - "host.docker.internal:host-gateway"

volumes:
  uptime-kuma-data:
    driver: local
```

**UI 設定步驟**：
1.  進入 **Settings** -> **Proxies** -> **Add Proxy**。
2.  Protocol: `SOCKS5`
3.  Host: `host.docker.internal`
4.  Port: `4001` (注意是 socat 的 port)
5.  勾選 **Default** 或在 Monitor 中個別套用。

### 2. Umami (PostgreSQL)
**`docker-compose.yml`**:
```yaml
services:
  umami:
    image: ghcr.io/umami-software/umami:postgresql-latest
    container_name: umami
    ports:
      - "3002:3000"
    environment:
      DATABASE_URL: postgresql://umami:umami@db:5432/umami
      DATABASE_TYPE: postgresql
      APP_SECRET: ${APP_SECRET:-replace-me-with-random-string}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:3000/api/heartbeat || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  db:
    image: postgres:15-alpine
    container_name: umami-db
    environment:
      POSTGRES_DB: umami
      POSTGRES_USER: umami
      POSTGRES_PASSWORD: umami
    volumes:
      - umami-db-data:/var/lib/postgresql/data
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U umami -d umami"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  umami-db-data:
    driver: local
```

### 3. Dash. (儀表板)
**`docker-compose.yml`**:
```yaml
services:
  dashdot:
    image: mauricenino/dashdot:latest
    container_name: dashdot
    restart: unless-stopped
    ports:
      - '3006:3001'
    volumes:
      - /:/mnt/host:ro
    privileged: true
    environment:
      - DASHDOT_WIDGET_LIST=os,cpu,storage,ram,network
```

### 4. Portainer CE
**`docker-compose.yml`**:
```yaml
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: always
    ports:
      - "8000:8000"
      - "9000:9000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
    driver: local
```

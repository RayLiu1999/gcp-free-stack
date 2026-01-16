# GCP 免費方案 + IPv6 + Cloudflare Tunnel 完全指南

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GCP Free Tier](https://img.shields.io/badge/GCP-Free%20Tier-4285F4?logo=google-cloud)](https://cloud.google.com/free)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Tunnel-F38020?logo=cloudflare)](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)

> 🎯 **目標**：在 GCP e2-micro 免費 VM 上實現 **$0 成本** 運行多個 Docker 服務，透過 IPv6 + Cloudflare Tunnel 安全暴露到網路。

---

## 📋 背景問題

自 **2024 年起**，GCP、AWS 等雲端服務商開始對外部 IPv4 位址收取固定費用：

| 項目 | 費用 |
|------|------|
| 外部 IPv4 位址 | ~$0.005 USD/小時 ≈ **$3.65 USD/月** |
| Cloud NAT | ~$4.67 USD/月 起 |

對於想要「完全免費」的開發者來說，這是一個必須解決的問題。

---

## ✅ 最終解決方案

**IPv6-Only + Cloudflare WARP Proxy + Cloudflare Tunnel**

```
┌─────────────────────────────────────────────────────────────────┐
│                  GCP VM (IPv6-Only, e2-micro)                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐    │
│   │ Uptime Kuma │    │   Umami     │    │   Portainer     │    │
│   │   :3001     │    │   :3002     │    │     :9000       │    │
│   └──────┬──────┘    └──────┬──────┘    └────────┬────────┘    │
│          │                  │                    │              │
│          └──────────────────┼────────────────────┘              │
│                             ▼                                   │
│                    ┌─────────────────┐                          │
│                    │   cloudflared   │◄──── Cloudflare Tunnel   │
│                    │   (container)   │      (IPv6 連出)          │
│                    └────────┬────────┘                          │
│                             │                                   │
├─────────────────────────────┼───────────────────────────────────┤
│   Docker Pull / IPv4 監控   │                                   │
│          ┌──────────────────┘                                   │
│          ▼                                                      │
│   ┌─────────────┐    ┌─────────────────────┐                   │
│   │    Socat    │◄───│  Cloudflare WARP    │                   │
│   │ 0.0.0.0:4001│    │  127.0.0.1:4000     │                   │
│   └─────────────┘    └──────────┬──────────┘                   │
│                                 │ WireGuard Tunnel              │
└─────────────────────────────────┼───────────────────────────────┘
                                  ▼
                       Cloudflare WARP Endpoint
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
              GitHub/GHCR               IPv4 監控目標
              Docker Hub
```

---

## 💰 成本對比

| 方案 | 每月成本 | 備註 |
|------|----------|------|
| 原生 Public IPv4 | ~$3.65 | ❌ 開始收費 |
| Cloud NAT | ~$4.67+ | ❌ 有固定費用 |
| **IPv6 + WARP + Tunnel** | **$0** | ✅ 完全免費 |

---

## 🐳 目前運行的服務

| 服務 | Port | 用途 | 配置檔 |
|------|------|------|--------|
| **Portainer CE** | 9000 | Docker 容器管理 | [portainer/](./portainer/) |
| **Uptime Kuma v2** | 3001 | 服務監控 | [uptime-kuma/](./uptime-kuma/) |
| **Umami** | 3002 | 網站流量分析 | [umami/](./umami/) |
| **IT-Tools** | 3003 | 開發者工具集 | [it-tools/](./it-tools/) |
| **Homer** | 3005 | 服務導航儀表板 | [homer/](./homer/) |
| **Dash.** | 3006 | 系統儀表板 | [dashdot/](./dashdot/) |

---

## 📚 技術文件

| 文件 | 說明 |
|------|------|
| [GCloud-SSH-Connection-Guide.md](./GCloud-SSH-Connection-Guide.md) | Mac 本地連線 GCP VM 指南（gcloud CLI 安裝、授權、SSH） |
| [GCP-Free-Cloudflare-Tunnel-IPv6-Guide.md](./GCP-Free-Cloudflare-Tunnel-IPv6-Guide.md) | VPC 網路模式轉換、IPv6 雙堆疊配置、核心效能優化 |
| [IPv6-Only-Docker-WARP-Guide.md](./IPv6-Only-Docker-WARP-Guide.md) | WARP Proxy 安裝、Socat 轉發、Docker Daemon 配置、服務部署 |
| [GCP-Cloud-NAT.md](./GCP-Cloud-NAT.md) | 📝 **技術紀錄** - Cloud NAT + Reverse Tunnel 原理解析 |
| ~~[GCP-Free-Cloudflare-Tunnel-Cloud-NAT-Guide.md](./GCP-Free-Cloudflare-Tunnel-Cloud-NAT-Guide.md)~~ | ⚠️ **已棄用** - Cloud NAT 會產生固定費用 |

---

## 🚀 快速開始

### 前置需求

- GCP 專案（e2-micro 免費配額）
- Cloudflare 帳號（免費方案即可）
- 一個託管在 Cloudflare 的域名

### 步驟概覽

#### 1️⃣ GCP 網路設定
```bash
# VPC 轉換為自訂模式（不可逆但必要）
# Console: VPC Network → 你的 VPC → 轉換為自訂模式

# 子網路開啟 IPv6 雙堆疊
# Console: VPC → Subnets → Edit → IPv6 access type: EXTERNAL

# VM 移除外部 IPv4（停止計費）
# Console: Compute Engine → VM → Edit → External IPv4: None
```

#### 2️⃣ 安裝 Cloudflare WARP (Proxy 模式)
```bash
# 安裝
curl -fsSL https://pkg.cloudflareclient.com/pubkey.gpg | sudo gpg --yes --dearmor --output /usr/share/keyrings/cloudflare-warp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/cloudflare-warp-archive-keyring.gpg] https://pkg.cloudflareclient.com/ $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/cloudflare-client.list
sudo apt update && sudo apt install cloudflare-warp -y

# 配置 Proxy 模式
sudo systemctl enable --now warp-svc
warp-cli registration new
warp-cli mode proxy
warp-cli proxy port 4000
warp-cli connect

# 驗證
curl -x socks5://127.0.0.1:4000 -4 ifconfig.me
```

#### 3️⃣ 設定 Socat 轉發
```bash
# 安裝
sudo apt install socat -y

# 建立 systemd 服務
sudo tee /etc/systemd/system/socat-proxy.service << 'EOF'
[Unit]
Description=Socat Port Forwarder for Docker/WARP
After=network.target warp-svc.service

[Service]
Type=simple
ExecStart=/usr/bin/socat TCP-LISTEN:4001,fork,bind=0.0.0.0 TCP:127.0.0.1:4000
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now socat-proxy
```

#### 4️⃣ 配置 Docker Daemon Proxy
```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf << 'EOF'
[Service]
Environment="HTTP_PROXY=socks5://127.0.0.1:4000"
Environment="HTTPS_PROXY=socks5://127.0.0.1:4000"
Environment="NO_PROXY=localhost,127.0.0.1,::1,.local,172.16.0.0/12,192.168.0.0/16,10.0.0.0/8"
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker
```

#### 5️⃣ 設定 Cloudflare Tunnel
```bash
# 在 Cloudflare Zero Trust Dashboard 建立 Tunnel，取得 TOKEN

# 啟動 cloudflared (強制 IPv6)
docker run -d --name cloudflared \
  --network host \
  -e TUNNEL_EDGE_IP_VERSION=6 \
  cloudflare/cloudflared:latest \
  tunnel --no-autoupdate run --token "你的TOKEN"
```

#### 6️⃣ 部署服務
```bash
cd portainer && docker compose up -d
cd ../uptime-kuma && docker compose up -d
cd ../umami && docker compose up -d
cd ../it-tools && docker compose up -d
cd ../homer && docker compose up -d
cd ../dashdot && docker compose up -d
```

---

## 🔧 關鍵技術點

### 為什麼用 WARP Proxy 模式？
- ✅ **不改系統路由表** - 不會導致 SSH 斷線
- ✅ **僅限特定流量使用** - Docker pull、監控 IPv4 網站
- ✅ **免費且穩定** - Cloudflare 官方支援

### 為什麼需要 Socat？
- WARP 預設只監聽 `127.0.0.1`
- Docker 容器無法直接訪問 localhost
- Socat 橋接到 `0.0.0.0:4001` 讓容器可用

### Cloudflare Tunnel 強制 IPv6
```bash
# 關鍵環境變數
TUNNEL_EDGE_IP_VERSION=6
```

---

## 🐛 常見問題

### Q: Docker pull timeout?
```bash
# 確認 WARP 連線狀態
warp-cli status

# 確認 Docker proxy 設定
sudo systemctl show --property=Environment docker
```

### Q: Uptime Kuma 無法監控 IPv4 網站?
在 UI 設定 SOCKS5 Proxy：
- Host: `host.docker.internal`
- Port: `4001`

### Q: cloudflared 無法連線?
```bash
# 檢查 IPv6 輸出防火牆
# GCP Console: VPC → Firewall → Egress rule
# 目的地: ::/0, 協定: TCP/UDP 7844
```

---

## 📁 專案結構

```
.
├── README.md                                    # 本文件
├── GCloud-SSH-Connection-Guide.md              # Mac gcloud CLI 連線指南
├── GCP-Free-Cloudflare-Tunnel-IPv6-Guide.md    # IPv6 網路設定指南
├── IPv6-Only-Docker-WARP-Guide.md              # WARP + Docker 部署指南
├── GCP-Cloud-NAT.md                            # Cloud NAT + Reverse Tunnel 技術紀錄
├── GCP-Free-Cloudflare-Tunnel-Cloud-NAT-Guide.md # (已棄用)
├── portainer/
│   └── docker-compose.yml
├── uptime-kuma/
│   └── docker-compose.yml
├── umami/
│   └── docker-compose.yml
├── it-tools/
│   └── docker-compose.yml
├── homer/
│   └── docker-compose.yml
└── dashdot/
    └── docker-compose.yml
```

---

## 📝 版本紀錄

| 日期 | 版本 | 變更 |
|------|------|------|
| 2026-01-17 | 1.0 | 初版，整合 IPv6 + WARP + Tunnel 方案 |

---

## 📜 License

MIT License - 自由使用，歡迎 Fork 和 Star ⭐

---

## 🔗 參考資源

- [Cloudflare Tunnel 官方文件](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [GCP Free Tier 說明](https://cloud.google.com/free)
- [Cloudflare WARP 客戶端](https://developers.cloudflare.com/warp-client/)
- [GCP VPC IPv6 設定](https://cloud.google.com/vpc/docs/using-ipv6)

---

**作者**: Backend Engineer (Taiwan)  
**最後更新**: 2026-01-17

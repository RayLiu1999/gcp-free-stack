# GCP 免費方案完全攻略：從踩坑到完美解決的旅程

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GCP Free Tier](https://img.shields.io/badge/GCP-Free%20Tier-4285F4?logo=google-cloud)](https://cloud.google.com/free)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Tunnel-F38020?logo=cloudflare)](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)

> 🎯 **最終目標**：在 GCP e2-micro 免費 VM 上實現 **$0 成本** 運行多個 Docker 服務，並安全暴露到公網。

這份文件記錄了我在追求「完全免費」過程中遇到的各種問題，以及如何一步步解決它們。如果你也遇到類似的情境，可以直接跳到對應的章節。

---

## 📖 問題解決旅程總覽

```
🎬 情境 1：想要簡單部署網站
    ↓ 使用 Cloudflare Tunnel ✅
    
💸 情境 2：發現 Public IP 開始收費
    ↓ 嘗試 Cloud NAT... 結果更貴 ❌
    ↓ 改用 IPv6-Only ✅
    
🔌 情境 3：IPv6 環境下 Docker pull 失敗
    ↓ 使用 Cloudflare WARP Proxy ✅
    
📡 情境 4：Uptime Kuma 無法監控 IPv4 網站
    ↓ 使用 Socat 轉發 WARP Proxy ✅
    
🎉 最終結果：完全免費 + 所有服務正常運作！
```

---

## 🎬 情境 1：想要簡單部署網站

### 問題
- 不想自己設定 Nginx 反向代理
- 不想處理 SSL 憑證（Let's Encrypt 設定麻煩）
- 想要一個簡單的方式把 Docker 服務暴露到公網

### 解決方案：Cloudflare Tunnel

Cloudflare Tunnel 可以：
- ✅ 自動處理 HTTPS（免費 SSL 憑證）
- ✅ 不需要設定 Nginx
- ✅ 內建 DDoS 防護
- ✅ 透過 Zero Trust 加強安全性

**這就是我最初選擇 Cloudflare Tunnel 的原因。**

📄 **相關文件**：目前 Tunnel 設定已整合在 [IPv6-Only-Docker-WARP-Guide.md](./IPv6-Only-Docker-WARP-Guide.md)

---

## � 情境 2：發現 GCP Public IP 開始收費

### 問題
2024 年起，GCP 開始對外部 IPv4 位址收費：

| 項目 | 費用 |
|------|------|
| 外部 IPv4 位址 | ~$0.005 USD/小時 ≈ **$3.65 USD/月** |

對於追求「完全免費」的我來說，這是不能接受的！

### 嘗試 1：Cloud NAT ❌

**想法**：移除 Public IP，用 Cloud NAT 讓 VM 可以出網，搭配 Cloudflare Tunnel 應該就能解決？

**結果**：
- ✅ 設定成功，服務正常運作
- ❌ **隔天發現帳單...Cloud NAT 比 Public IP 還貴！**

| 方案 | 每月成本 |
|------|----------|
| Public IPv4 | ~$3.65 |
| Cloud NAT | **~$4.67+** |

**結論**：此方案放棄，但技術原理值得記錄。

📄 **相關文件**：
- [GCP-Cloud-NAT.md](./GCP-Cloud-NAT.md) - Cloud NAT + Reverse Tunnel 技術原理（值得學習）
- ~~[GCP-Free-Cloudflare-Tunnel-Cloud-NAT-Guide.md](./GCP-Free-Cloudflare-Tunnel-Cloud-NAT-Guide.md)~~ - 實作指南（已棄用）

---

### 嘗試 2：IPv6-Only ✅

**發現**：GCP 的 IPv6 目前是**免費**的！

**做法**：
1. 將 VPC 轉換為「自訂模式」（不可逆但必要）
2. 子網路開啟 IPv6 雙堆疊（Dual-stack）
3. VM 移除外部 IPv4，只保留 IPv6
4. Cloudflare Tunnel 設定 `TUNNEL_EDGE_IP_VERSION=6` 強制 IPv6 連出

**結果**：
- ✅ **完全免費！**
- ✅ Cloudflare Tunnel 正常運作
- ⚠️ 但是新問題出現了...

📄 **相關文件**：[GCP-Free-Cloudflare-Tunnel-IPv6-Guide.md](./GCP-Free-Cloudflare-Tunnel-IPv6-Guide.md)

---

## 🔌 情境 3：IPv6 環境下 Docker pull 失敗

### 問題
切換到 IPv6-Only 後，執行 `docker pull` 竟然失敗了！

```bash
docker pull ghcr.io/umami-software/umami:postgresql-latest
# Error: timeout
```

**原因**：Docker Hub、GHCR 等 registry 主要還是 IPv4，IPv6-Only 的 VM 無法連線。

### 解決方案：Cloudflare WARP Proxy

使用 Cloudflare WARP 的 **Proxy 模式**（不是 VPN 模式！）：

```bash
# 安裝 WARP
sudo apt install cloudflare-warp -y

# 設定為 Proxy 模式（關鍵：不會改系統路由，不會斷 SSH）
warp-cli mode proxy
warp-cli proxy port 4000
warp-cli connect

# 設定 Docker 使用 Proxy
sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf << 'EOF'
[Service]
Environment="HTTP_PROXY=socks5://127.0.0.1:4000"
Environment="HTTPS_PROXY=socks5://127.0.0.1:4000"
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker
```

**結果**：
- ✅ Docker pull 成功！
- ⚠️ 但是 Uptime Kuma 還是有問題...

📄 **相關文件**：[IPv6-Only-Docker-WARP-Guide.md](./IPv6-Only-Docker-WARP-Guide.md)

---

## 📡 情境 4：Uptime Kuma 無法監控 IPv4 網站

### 問題
Uptime Kuma 跑起來了，但是監控 IPv4 網站時全部顯示 Timeout！

**原因**：
- WARP Proxy 只監聽 `127.0.0.1:4000`
- Docker 容器無法直接訪問宿主機的 localhost
- 所以 Uptime Kuma 容器打不到 WARP Proxy

### 解決方案：Socat 轉發

用 `socat` 把 WARP 的 `127.0.0.1:4000` 轉發到 `0.0.0.0:4001`，讓容器可以透過 `host.docker.internal:4001` 連到 Proxy。

```bash
# 建立 systemd 服務
sudo tee /etc/systemd/system/socat-proxy.service << 'EOF'
[Unit]
Description=Socat Port Forwarder for Docker/WARP
After=network.target warp-svc.service

[Service]
Type=simple
ExecStart=/usr/bin/socat TCP-LISTEN:4001,fork,bind=0.0.0.0 TCP:127.0.0.1:4000
Restart=always

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable --now socat-proxy
```

**Uptime Kuma UI 設定**：
- Settings → Proxies → Add Proxy
- Protocol: `SOCKS5`
- Host: `host.docker.internal`
- Port: `4001`

**結果**：
- ✅ Uptime Kuma 可以監控 IPv4 網站了！
- 🎉 **所有問題都解決了！**

📄 **相關文件**：[IPv6-Only-Docker-WARP-Guide.md](./IPv6-Only-Docker-WARP-Guide.md)

---

## 🏆 最終架構

```
┌─────────────────────────────────────────────────────────────────┐
│                  GCP VM (IPv6-Only, e2-micro)                   │
│                         完全免費！                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────┐   ┌─────────────┐   ┌─────────────────┐      │
│   │ Uptime Kuma │   │   Umami     │   │    Homer        │      │
│   │   :3001     │   │   :3002     │   │    :3005        │      │
│   └──────┬──────┘   └──────┬──────┘   └────────┬────────┘      │
│          │                 │                   │                │
│          └─────────────────┼───────────────────┘                │
│                            ▼                                    │
│                   ┌─────────────────┐                           │
│                   │   cloudflared   │◄──── Cloudflare Tunnel    │
│                   │   (container)   │      (IPv6 連出，免費！)   │
│                   └────────┬────────┘                           │
│                            │                                    │
├────────────────────────────┼────────────────────────────────────┤
│   【解決 IPv6→IPv4 問題】   │                                    │
│                            │                                    │
│   Docker Daemon ───────────┴──────► WARP (127.0.0.1:4000)       │
│                                           │                     │
│   Uptime Kuma ──► Socat (0.0.0.0:4001) ──┘                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                            │ WireGuard Tunnel
                            ▼
                  Cloudflare WARP Endpoint
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
        GitHub/GHCR                 IPv4 監控目標
        Docker Hub
```

---

## 💰 成本總結

| 項目 | 成本 |
|------|------|
| GCP e2-micro VM | 免費 |
| 外部 IPv4 | ~~$3.65/月~~ → **$0**（已移除） |
| 外部 IPv6 | 免費 |
| Cloud NAT | ~~$4.67/月~~ → **$0**（未使用） |
| Cloudflare Tunnel | 免費 |
| Cloudflare WARP | 免費 |
| **總計** | **$0** |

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

## 📚 技術文件索引

### 實作指南（目前使用中）

| 文件 | 說明 |
|------|------|
| [GCloud-SSH-Connection-Guide.md](./GCloud-SSH-Connection-Guide.md) | Mac 本地連線 GCP VM（gcloud CLI 安裝、授權、SSH） |
| [GCP-Free-Cloudflare-Tunnel-IPv6-Guide.md](./GCP-Free-Cloudflare-Tunnel-IPv6-Guide.md) | VPC 轉自訂模式、IPv6 雙堆疊配置、核心效能優化 |
| [IPv6-Only-Docker-WARP-Guide.md](./IPv6-Only-Docker-WARP-Guide.md) | WARP Proxy、Socat 轉發、Docker 配置、服務部署 |

### 技術紀錄（學習參考）

| 文件 | 說明 |
|------|------|
| [GCP-Cloud-NAT.md](./GCP-Cloud-NAT.md) | Cloud NAT + Reverse Tunnel 原理解析（雖然沒用但技術很棒） |

### 已棄用

| 文件 | 說明 |
|------|------|
| ~~[GCP-Free-Cloudflare-Tunnel-Cloud-NAT-Guide.md](./GCP-Free-Cloudflare-Tunnel-Cloud-NAT-Guide.md)~~ | ⚠️ Cloud NAT 會產生固定費用，不符合「完全免費」目標 |

---

## 📁 專案結構

```
.
├── README.md                                    # 本文件（問題解決旅程）
├── GCloud-SSH-Connection-Guide.md              # Mac gcloud CLI 連線指南
├── GCP-Free-Cloudflare-Tunnel-IPv6-Guide.md    # IPv6 網路設定指南
├── IPv6-Only-Docker-WARP-Guide.md              # WARP + Docker 部署指南
├── GCP-Cloud-NAT.md                            # Cloud NAT 技術紀錄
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

## 🚀 快速開始

如果你想複製這套架構，請依序閱讀：

1. **[GCloud-SSH-Connection-Guide.md](./GCloud-SSH-Connection-Guide.md)** - 先搞定連線
2. **[GCP-Free-Cloudflare-Tunnel-IPv6-Guide.md](./GCP-Free-Cloudflare-Tunnel-IPv6-Guide.md)** - 設定 IPv6 網路
3. **[IPv6-Only-Docker-WARP-Guide.md](./IPv6-Only-Docker-WARP-Guide.md)** - 安裝 WARP + 部署服務

整個過程大約 30 分鐘。

---

## 📝 版本紀錄

| 日期 | 版本 | 變更 |
|------|------|------|
| 2026-01-17 | 1.1 | 重構 README，改為「問題解決旅程」敘事方式 |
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

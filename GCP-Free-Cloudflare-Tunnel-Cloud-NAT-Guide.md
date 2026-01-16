# GCP Free Tier + Cloudflare Tunnel + Cloud NAT 完整設定指南 (原本以為免費，但其實 Cloud NAT 會固定收費，其實蠻貴，故不使用)

**目標**：在 GCP free tier VM（無 public IP）上跑 Docker 服務，透過 Cloudflare Tunnel 安全暴露到網路，0 成本。

---

## 架構概圖

```
Docker 服務 (VM 內)
    ↓
cloudflared (container)
    ↓ [主動連接]
Cloud NAT (1024 ports/VM)
    ↓ [出站 TCP 7844]
Cloudflare Edge (多個 region)
    ↓
Zero Trust / Public Hostname
    ↓
訪客 (internet)
```

**關鍵**：VM 無 public IP，但 cloudflared 主動連 Cloudflare，訪客流量全走 Cloudflare 中繼。

---

## 前置需求

- GCP 專案 (free tier e2-micro 足夠)
- Cloudflare 域名 (免費帳號可)
- Cloudflare Zero Trust 啟用 (free tier)
- 5-10 分鐘設定時間

---

## 步驟 1：移除 VM Public IP（省錢）

### 1.1 GCP Console
```
Compute Engine → VM instances → 你的 VM → Edit

Network interfaces → External IPv4: 刪除
儲存
```

**結果**：VM 無法直接被外網 ping，但可透過 Cloud NAT 出網。

---

## 步驟 2：建立 Cloud Router（NAT 的大腦）

### 2.1 建立 Router

```
VPC Network → Cloud Routers → Create Router

名稱: my-nat-router
網路: default
區域: 你的 VM region (e.g. us-west1, asia-east1)
BGP 對等點保持運作間隔: 40 (預設)
BGP ID: 留空 (自動)

→ 建立 (10 秒)
```

**檢查 VM region**：
```bash
# Cloud Shell
gcloud compute instances list --project=你的PROJECT_ID --filter="status:RUNNING"
# 看 Zone，取前綴為 region (e.g. us-west1-b → us-west1)
```

---

## 步驟 3：建立 Cloud NAT（關鍵：port exhaustion 解救）

### 3.1 建立 NAT Gateway

```
VPC Network → NAT Gateway → Create NAT gateway

閘道名稱: my-nat
NAT 類型: 公開
網路: default
區域: 你的 region (與 router 同)
Cloud Router: my-nat-router (剛建的)

來源端點類型: VM 執行個體、GKE 節點、無伺服器端點
來源 IPv4 子網路: default (全選)
Cloud NAT IP: 自動分配
網路服務級別: 進階 (預設，free)

→ 建立 (1-2 分)
```

### 3.2 調整 NAT 進階設定（**超重要**）

```
NAT Gateway → my-nat → Edit

進階設定 → 展開

通訊埠分配 → 動態通訊埠分配: 停用 (保持)

每個 VM 執行個體的最低通訊埠數量: 64 → **改 1024**
  (default 64 ports 會 exhaustion，cloudflared 多連線容易 timeout)

已建立的 TCP: 1200s → **改 1800s**

暫時性 TCP: 30s (保持)

→ 儲存 (等 2-5 分生效)
```

**為什麼？**
- cloudflared 連 Cloudflare edge 需要多個 port（retry、多 IP）。
- 64 ports 根本不夠 → timeout。
- 1024 單 VM 超穩。
- free tier 無額外費用。

---

## 步驟 4：GCP Firewall Egress Rule（讓 cloudflared 出網）

### 4.1 建立 Egress Rule

```
VPC Network → Firewall → Create Firewall Rule

名稱: allow-cloudflare-tunnel-egress
說明: Allow Cloudflare Tunnel outbound

網路: default
優先順序: 900

流量方向: **輸出 (Egress)**
相符時執行的動作: **允許**

目標: 全部套用 (或加你的 VM tag)

來源篩選器: 無 (egress 不填來源)

**目的地篩選器: IPv4 範圍**
  目的地 IPv4 範圍: **198.41.0.0/16** (Cloudflare edge range)

通訊協定和通訊埠:
  - TCP: 7844
  - UDP: 7844

→ 建立
```

**為什麼 198.41.0.0/16？**
- Cloudflare 官方 anycast IP，cloudflared 連這裡。
- 只開給 Cloudflare，其他都擋（安全）。

---

## 步驟 5：Cloudflare Zero Trust 建立 Tunnel

### 5.1 建立 Tunnel Token

```
Cloudflare Dashboard → Zero Trust → Networks → Tunnels

Create a tunnel
→ Cloudflare Tunnel
→ 名稱: my-tunnel
→ 點 Docker (會產生長 TOKEN)

複製 TOKEN (超長那串，包含 "eyJ...")
```

### 5.2 在 GCP VM 啟動 cloudflared

```bash
# VM SSH

# 用 host network (避免 Docker NAT 再層疊)
# 用 http2 protocol (TCP，UDP 有時被 NAT 卡)
# --no-autoupdate (Docker 環境 update 卡)

docker run -d --name cloudflared \
  --network host \
  cloudflare/cloudflared:latest \
  tunnel --no-autoupdate run \
  --token "你的超長TOKEN" \
  --protocol http2

# 看 log
docker logs -f cloudflared
```

**預期 log**：
```
INF Tunnel connection curve preferences: [...]
INF Registered tunnel connection connIndex=0 connection=xxx event=0 ip=198.41.xxx location=sea01 protocol=http2
INF Registered tunnel connection connIndex=1 ...
INF Registered tunnel connection connIndex=2 ...
```

多個 connIndex = 高可用，good！

### 5.3 檢查 Zero Trust Dashboard

```
Zero Trust → Networks → Tunnels → my-tunnel
→ 狀態: Healthy (綠色)
```

---

## 步驟 6：暴露你的 Docker 服務

### 6.1 加 Public Hostname

```
Tunnels → my-tunnel → Configure → Public Hostname → Add public hostname

Subdomain: docker  (或 app / service 名稱)
Domain: yourdomain.com (你的 Cloudflare 域名)
Type: HTTP
URL: http://127.0.0.1:3000  (你的 Docker 服務本地 port)

→ 儲存
```

**example**：
- Subdomain: `portainer`
- Domain: `example.com`
- URL: `http://127.0.0.1:9000`
- → Result: `portainer.example.com`

### 6.2 Test

```
瀏覽 https://docker.yourdomain.com
→ 看到你的 Docker 服務頁面
→ 成功！
```

---

## 步驟 7：加強安全（選做）

### 7.1 Zero Trust Access

```
Zero Trust → Access → Applications → Add an application

Application name: Portainer
Subdomain: portainer
Domain: example.com
Type: Self-hosted

Policy:
  Action: Allow
  Include: Emails ending in @gmail.com

→ 儲存
```

**結果**：訪客需要 Google login 才看得到。

### 7.2 Docker Compose 永久化（推薦）

```yaml
# docker-compose.yml

version: '3'
services:
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: unless-stopped
    network_mode: host
    command: tunnel --no-autoupdate run --token ${CLOUDFLARE_TOKEN}
    environment:
      CLOUDFLARE_TOKEN: ${CLOUDFLARE_TOKEN}

  # 你的其他服務
  app:
    image: your-app:latest
    ports:
      - "3000:3000"
    restart: unless-stopped
```

```bash
# 啟動
CLOUDFLARE_TOKEN="你的TOKEN" docker-compose up -d
```

---

## 監控 & 維護

### 監控清單

| 項目 | 檢查位置 | 預期值 |
|------|----------|--------|
| Tunnel 狀態 | Zero Trust → Tunnels | Healthy (綠) |
| 連線數 | cloudflared logs | connIndex=0/1/2... (≥2 best) |
| NAT port 使用 | GCP NAT → Monitoring | Ports exhausted: 0 |
| NAT 流量 | GCP NAT → Monitoring | 小 (<100MB/月) |

### Log 監看

```bash
# 實時看 tunnel log
docker logs -f cloudflared

# 常見 good logs
"Registered tunnel connection"        # 連上
"Connection refused"                  # 檢查 Docker port
"i/o timeout"                         # NAT port exhaustion（等或調 min ports）
```

### 重啟 cloudflared

```bash
docker restart cloudflared
docker logs -f cloudflared  # 確認重連
```

---

## 成本分析

| 項目 | 成本 |
|------|------|
| GCP e2-micro VM | 免費 (free tier) |
| Public IP | 0 (已移除) |
| Cloud NAT | 免費 (standard tier 200GB/月) |
| Cloudflare Zero Trust | 免費 (50 users) |
| cloudflared 連線 | 免費 |
| **總計** | **$0** |

**唯一可能費用**：如果超過 free tier 配額（不太可能）。

---

## 常見問題排查

### Q1: cloudflared 一直 timeout (dial tcp xxx:7844: i/o timeout)

**A**: NAT port 不足或 firewall 卡。

```bash
# 檢查
1. NAT min ports: 應該 ≥1024 (檢查 GCP NAT Edit)
2. Firewall: 198.41.0.0/16 tcp/udp:7844 (檢查 VPC Firewall)
3. 等 NAT 生效: 改完設定後等 2-5 分

# 驗證
nc -zv 198.41.200.33 7844 && echo "OK" || echo "FAIL"
```

### Q2: 訪客看不到服務

**A**: Public Hostname 設定或 DNS。

```bash
# 檢查
1. Tunnel 狀態: Healthy?
2. Public Hostname: URL 對嗎? port 對嗎?
3. DNS: nslookup docker.example.com → 應該指 Cloudflare
4. 等 DNS 生效: 1-2 分

# 測試
curl -v https://docker.example.com
```

### Q3: Docker port 改了要同步 Cloudflare

```bash
# 改了 Docker port (e.g. 3000 → 8080)
# Cloudflare 要同步

Tunnels → Configure → 編輯 Public Hostname
URL: http://127.0.0.1:3000 → http://127.0.0.1:8080
儲存
```

### Q4: 想加更多服務

```bash
# 多個服務都可以加 Public Hostname

服務1: docker1.example.com → http://127.0.0.1:3000
服務2: docker2.example.com → http://127.0.0.1:9000
服務3: docker3.example.com → http://127.0.0.1:8080

都走同一條 tunnel，穩定高效。
```

---

## 備份 & 恢復

### 備份 Tunnel

```bash
# Tunnel 本身由 Cloudflare 託管，會自動保存

# 但建議備份 config (若用 config 檔)
docker exec cloudflared cat /etc/cloudflared/config.yml > backup-config.yml

# 備份 docker-compose.yml (保存環境變數)
cp docker-compose.yml backup-docker-compose.yml
```

### 恢復

```bash
# Tunnel 繼續用 token，cloudflared 重啟自動重連
docker restart cloudflared

# 若換機器，用同一個 token 跑新 cloudflared
# 會自動認回舊的 tunnel
```

---

## 進階（可選）

### 加 WARP 客戶端連線

```
Zero Trust → Networks → Tunnels → 你的 tunnel
Warp routing: enable

→ WARP 客戶端也能連
```

### 內網多台 VM

```
每台 VM 建一個 cloudflared (同一個 tunnel)
→ 負載均衡 + 高可用

cloudflared container 數: 多個
→ 自動分散流量
```

### 記錄 + 分析

```
GCP NAT → 記錄功能: 開啟
→ Cloud Logging 查詳細流量

Cloudflare → Analytics: 看訪客數 / 流量
```

---

## 總結速查表

| 動作 | 位置 | 時間 |
|------|------|------|
| 移除 Public IP | VM Edit | 1 分 |
| 建 Router | VPC Routers | 1 分 |
| 建 NAT | VPC NAT | 2 分 |
| 調 NAT ports | NAT Edit | 1 分 |
| 加 Firewall rule | VPC Firewall | 1 分 |
| 建 Tunnel | Zero Trust | 2 分 |
| 啟動 cloudflared | VM SSH | 1 分 |
| 加 Public Hostname | Tunnels Configure | 1 分 |
| 總計 | — | **~12 分** |

---

## 參考資源

- **Cloudflare Tunnel Doc**: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/
- **GCP Cloud NAT**: https://cloud.google.com/nat/docs/overview
- **GCP Free Tier**: https://cloud.google.com/free

---

## 版本紀錄

| 日期 | 版本 | 變更 |
|------|------|------|
| 2026-01-14 | 1.0 | 初版，基於 Cloudflare Tunnel + GCP free tier |

**最後更新**: 2026-01-14  
**作者**: Backend Engineer (Taiwan)  
**用途**: GCP Free VM Docker 內網穿透完全指南

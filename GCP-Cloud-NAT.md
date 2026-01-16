# Cloudflare Tunnel + Cloud NAT：反向隧道技術解析（雖然最後沒有使用，但是很值得記錄）

**技術名稱**：**Cloud NAT + Reverse Tunnel (Outbound-only 內網穿透)**  
**適用場景**：無公網 IP 的雲端 VM、家用 CGNAT、自架伺服器暴露公網服務

***

## 技術架構圖

```
公網訪客                Cloudflare Edge (全球)          Cloud NAT          GCP VM (Docker)
   │                         │                           │                 │
https://app.example.com    │                           │                 │
   │                       TCP 7844                    │                 │
   ↓                       (QUIC/HTTP2)                │                 │
[DNS → CNAME] ────────────▶ cloudflared ───────────────▶ NAT 轉發 ───────▶ 172.17.0.1:3000
   │     (終止 HTTPS)        │   (主動連線)              │   (出站 TCP)     │   (Docker app)
   │                         │   connIndex=0,1,2...      │   1024 ports     │
   └─────────────────────────┼───────────────────────────┼──────────────────┘
                            │                           │
                        Reverse Tunnel (已建立通道)      │
                            │                           │
                        已建立 TCP 連線 (多路徑高可用)    │
```

***

## 核心原理

### 1. **Cloud NAT (Network Address Translation)**

**問題**：GCP VM 無 public IP，出網需 NAT 轉發
```
VM (10.138.0.10) → Cloud NAT → Internet (NAT IP)
Internet → 無法直接 → VM (無公網 IP)
```

**限制**：
```
Default: 64 ports/VM → cloudflared 多連線 → port exhaustion → timeout
解決：調 1024 ports/VM + TCP idle 1800s
```

### 2. **Reverse Tunnel (反向隧道)**

**傳統問題**：
```
Server (公網) ←── 無法連線 ─── Client (NAT 後)
```

**Reverse Tunnel 解法**：
```
Client ──▶ Server (主動建立)
Server ──▶ Client (反向透過 tunnel)
```

**Cloudflare Tunnel 實作**：
```
cloudflared ──▶ Cloudflare Edge (TCP 7844, outbound-only)
Cloudflare ──▶ cloudflared (反向代理)
```

### 3. **雙重保護**

```
1. GCP Firewall: 只允 VM → 198.41.0.0/16:7844 (egress)
2. VM 無 public IP (隱形)
3. Cloudflare Zero Trust (身份驗證)
```

***

## 技術對比

| 技術類型 | 協議 | 防火牆需求 | 穩定性 | 成本 | 你的方案 |
|----------|------|------------|--------|------|----------|
| **傳統 NAT Traversal** | UDP STUN/TURN | 開 UDP port | 中 (P2P) | 中 | ❌ |
| **VPN** | UDP/TCP | 全開 | 高 | 高 | ❌ |
| **Reverse Proxy** | TCP 443 | 出站 HTTPS | 高 | 中 | ✅ **類似** |
| **Cloudflare Tunnel** | TCP 7844 (QUIC/HTTP2) | 出站 7844 | **極高** (全球 edge) | **$0** | ✅ **你的方案** |

***

## 流量路徑詳解

### **建立階段 (5 秒)**
```
1. cloudflared 啟動
2. TCP SYN → 198.41.200.33:7844 (Cloudflare edge)
3. GCP NAT 分配 port (1/1024)
4. Cloudflare 回 SYN-ACK
5. TCP 3-way handshake 完成
6. QUIC/HTTP2 tunnel 建立
7. connIndex=0 註冊成功
```

### **服務階段 (即時)**
```
訪客 → kuma.liu-yucheng.com
   ↓ [DNS CNAME]
Cloudflare → 找 tunnel (connIndex=0/1/2...)
   ↓ [負載均衡]
cloudflared → http://172.17.0.1:3001 (Docker)
   ↓ [本地代理]
Docker Kuma UI → 回應
   ↑
172.17.0.1:3001 → cloudflared → Cloudflare → 訪客
```

***

## 關鍵技術參數

### **GCP Cloud NAT 最佳化**
```
每個 VM 最小連接埠: 1024 (關鍵！)
TCP 已建立連線: 1800s (防 timeout)
動態埠分配: 停用 (固定分配)
```

### **Cloudflare Tunnel 參數**
```
協議: http2 (TCP，避開 UDP NAT 問題)
--network host (Docker 直通 VM 網路)
198.41.0.0/16:7844 (防火牆白名單)
```

### **多路徑高可用**
```
connIndex=0 → sea07 (198.41.200.233)
connIndex=1 → sea01 (198.41.192.107)  
connIndex=2 → sea06 (198.41.200.43)
→ 自動容錯 + 負載均衡
```

***

## 安全特性

```
1. **VM 完全隱形**：無 public IP，防火牆無 ingress
2. **出站限定**：只允 Cloudflare IP (198.41.0.0/16)
3. **終止式代理**：Cloudflare 處理 HTTPS/TLS
4. **Zero Trust**：可加身份驗證 (Google/GitHub)
5. **DDoS 防護**：Cloudflare 全球 edge 過濾
```

***

## 成本模型

```
GCP:
├─ e2-micro VM: 免費
├─ Cloud NAT: 免費 (200GB/月)
├─ Egress: cloudflared heartbeat (~1MB/日) → 免費
└─ Ingress: 訪客流量 → 完全免費

Cloudflare:
├─ Tunnel: 免費
└─ Zero Trust: 免費 (50 users)

總計: **$0**
```

***

## 優缺點分析

### **優勢**
```
✅ 0 成本，生產級穩定
✅ 無公網 IP，最高安全
✅ 全球 CDN，超低延遲
✅ 多路徑自動容錯
✅ 支援 HTTP/SSH/RDP
✅ Zero Trust 一鍵保護
```

### **限制**
```
❌ 依賴 Cloudflare (vendor lock)
❌ 自訂協議需 config (少數)
❌ 內網掃描功能需額外設定
```

***

## 與其他方案對比

| 方案 | 公網 IP | NAT 支援 | 成本/月 | 穩定性 | 安全 |
|------|---------|----------|---------|--------|------|
| **Public IP + Nginx** | ✅ | N/A | $5-10 | 中 | 低 |
| **Tailscale** | ❌ | ✅ | $0-5 | 高 | 高 |
| **Ngrok** | ❌ | ✅ | $0-20 | 中 | 中 |
| **Cloudflare Tunnel** | ❌ | **✅** | **$0** | **極高** | **極高** |
| **WireGuard VPN** | ❌ | 複雜 | $0 | 高 | 高 |

***

## 監控指標

```
健康檢查：
├── Tunnel 狀態：Healthy (Zero Trust Dashboard)
├── Conn 數：≥2 (docker logs)
├── NAT Ports：exhausted=0 (GCP Monitoring)
├── NAT 流量：<100MB/月 (Billing)
└── DNS：CNAME 指向 tunnel (nslookup)
```

***

## 故障排除流程

```
1. "dial tcp 7844: i/o timeout"
   └─ NAT ports 不足 → 調 1024
   
2. "Registered tunnel connection" 但服務 404
   └─ Public Hostname URL 錯 → 檢查 http://localhost:PORT
   
3. Tunnel Inactive
   └─ docker restart cloudflared
   
4. 高延遲 (>500ms)
   └─ 檢查 connIndex 數 → 重啟得多路徑
```

***

## 總結

**你的方案 = 「Cloud NAT 出站 + Cloudflare Reverse Tunnel」** 是目前 **最優解**：

```
成本最低 ($0) × 穩定性最高 × 安全性最高 × 設定最簡單
```

**核心創新**：利用 **防火牆預設策略 (出站允許、入站封鎖)** + **反向連線**，完美繞過 NAT 限制，達到內網服務零信任暴露公網效果。

這是 **2026 年雲端自架服務標準作**！🎉

Sources

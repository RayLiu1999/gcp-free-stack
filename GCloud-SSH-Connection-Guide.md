# Mac 本地連線 GCP VM 完整指南 (gcloud CLI)

本指南說明如何在 macOS 上安裝 Google Cloud CLI，並透過 SSH 連線到 GCP 虛擬機。

---

## 前置需求

- macOS（Intel 或 Apple Silicon）
- GCP 帳號及專案
- 已建立的 GCP VM 執行個體

---

## 步驟 1：安裝 Google Cloud CLI

### 方法一：使用 Homebrew（推薦）

```bash
# 安裝 gcloud CLI
brew install --cask google-cloud-sdk

# 驗證安裝
gcloud version
```

### 方法二：官方安裝腳本

```bash
# 下載並執行安裝腳本
curl https://sdk.cloud.google.com | bash

# 重新載入 shell 設定
exec -l $SHELL

# 驗證安裝
gcloud version
```

### 方法三：手動下載

1. 前往 [Google Cloud SDK 下載頁面](https://cloud.google.com/sdk/docs/install)
2. 下載對應的 macOS 版本：
   - **Apple Silicon (M1/M2/M3)**: `google-cloud-cli-xxx-darwin-arm.tar.gz`
   - **Intel**: `google-cloud-cli-xxx-darwin-x86_64.tar.gz`
3. 解壓並執行：
   ```bash
   tar -xzf google-cloud-cli-*.tar.gz
   ./google-cloud-sdk/install.sh
   ```

---

## 步驟 2：初始化 gcloud CLI

```bash
gcloud init
```

執行後會出現互動式設定：

```
Welcome! This command will take you through the configuration of gcloud.

Pick configuration to use:
 [1] Create a new configuration
 [2] Re-initialize this configuration with new settings
Please enter your numeric choice: 1

Enter configuration name: default
```

---

## 步驟 3：登入 Google 帳號

```bash
gcloud auth login
```

**流程**：
1. 終端機會顯示一個 URL
2. 自動開啟瀏覽器（或手動複製 URL 到瀏覽器）
3. 選擇你的 Google 帳號並授權
4. 授權成功後，終端機會顯示：
   ```
   You are now logged in as [your-email@gmail.com].
   ```

---

## 步驟 4：設定預設專案

### 查看可用專案
```bash
gcloud projects list
```

輸出範例：
```
PROJECT_ID          NAME                PROJECT_NUMBER
my-gcp-project      My GCP Project      123456789012
another-project     Another Project     987654321098
```

### 設定預設專案
```bash
gcloud config set project <你的專案ID>

# 範例
gcloud config set project my-gcp-project
```

### 驗證設定
```bash
gcloud config list
```

輸出：
```
[core]
account = your-email@gmail.com
project = my-gcp-project
```

---

## 步驟 5：設定預設區域（可選但推薦）

```bash
# 設定預設 region
gcloud config set compute/region us-west1

# 設定預設 zone
gcloud config set compute/zone us-west1-b
```

---

## 步驟 6：SSH 連線到 VM

### 查看 VM 列表
```bash
gcloud compute instances list
```

輸出範例：
```
NAME        ZONE        MACHINE_TYPE  PREEMPTIBLE  INTERNAL_IP  EXTERNAL_IP  STATUS
my-vm       us-west1-b  e2-micro                   10.138.0.2                RUNNING
```

> ⚠️ **注意**：如果你的 VM 沒有外部 IP（如本專案的 IPv6-only 設定），`EXTERNAL_IP` 欄位會是空的。

### SSH 連線

#### 有外部 IP 的 VM
```bash
gcloud compute ssh <VM名稱> --zone=<zone>

# 範例
gcloud compute ssh my-vm --zone=us-west1-b
```

#### 無外部 IP 的 VM（透過 IAP Tunnel）
```bash
gcloud compute ssh <VM名稱> --zone=<zone> --tunnel-through-iap

# 範例
gcloud compute ssh my-vm --zone=us-west1-b --tunnel-through-iap
```

**首次連線**會自動：
1. 生成 SSH 金鑰對
2. 將公鑰上傳到 GCP 專案
3. 建立連線

---

## 步驟 7：設定 IAP（Identity-Aware Proxy）權限

如果你的 VM 沒有外部 IP，需要透過 IAP Tunnel 連線。

### 啟用 IAP API
```bash
gcloud services enable iap.googleapis.com
```

### 設定防火牆規則（允許 IAP）
```bash
gcloud compute firewall-rules create allow-ssh-iap \
    --direction=INGRESS \
    --priority=1000 \
    --network=default \
    --action=ALLOW \
    --rules=tcp:22 \
    --source-ranges=35.235.240.0/20 \
    --description="Allow SSH from IAP"
```

> 📝 `35.235.240.0/20` 是 Google IAP 的來源 IP 範圍。

### 授予 IAP Tunnel 權限
在 GCP Console 中：
```
IAM & Admin → IAM → 找到你的帳號
→ 編輯 → 新增角色 → IAP-secured Tunnel User
```

或使用 CLI：
```bash
gcloud projects add-iam-policy-binding <專案ID> \
    --member=user:<你的email> \
    --role=roles/iap.tunnelResourceAccessor
```

---

## 常用指令速查表

| 動作 | 指令 |
|------|------|
| 查看目前設定 | `gcloud config list` |
| 切換專案 | `gcloud config set project <專案ID>` |
| 查看 VM 列表 | `gcloud compute instances list` |
| SSH 連線 | `gcloud compute ssh <VM名稱> --zone=<zone>` |
| SSH (無外部IP) | `gcloud compute ssh <VM名稱> --zone=<zone> --tunnel-through-iap` |
| 啟動 VM | `gcloud compute instances start <VM名稱> --zone=<zone>` |
| 停止 VM | `gcloud compute instances stop <VM名稱> --zone=<zone>` |
| 查看專案列表 | `gcloud projects list` |
| 重新登入 | `gcloud auth login` |
| 登出 | `gcloud auth revoke` |

---

## 進階：設定 SSH Config（可選）

為了更方便連線，可以將 gcloud SSH 設定加入本地 SSH config：

```bash
# 生成 SSH config
gcloud compute config-ssh
```

這會在 `~/.ssh/config` 中加入類似以下的設定：

```
Host my-vm.us-west1-b.my-gcp-project
    HostName <外部IP或內部IP>
    IdentityFile ~/.ssh/google_compute_engine
    UserKnownHostsFile ~/.ssh/google_compute_known_hosts
```

之後可以直接使用：
```bash
ssh my-vm.us-west1-b.my-gcp-project
```

---

## 故障排除

### Q: 連線時出現 Permission denied
```bash
# 重新生成 SSH 金鑰
gcloud compute os-login ssh-keys remove --key-file=~/.ssh/google_compute_engine.pub
gcloud compute ssh <VM名稱> --zone=<zone>
```

### Q: IAP Tunnel 連線失敗
```bash
# 確認 IAP API 已啟用
gcloud services list --enabled | grep iap

# 確認防火牆規則
gcloud compute firewall-rules list --filter="name:allow-ssh-iap"
```

### Q: 連線逾時
```bash
# 檢查 VM 狀態
gcloud compute instances describe <VM名稱> --zone=<zone> --format="get(status)"

# 確認是 RUNNING 狀態
```

---

## 參考資源

- [Google Cloud CLI 安裝指南](https://cloud.google.com/sdk/docs/install)
- [gcloud compute ssh 文件](https://cloud.google.com/sdk/gcloud/reference/compute/ssh)
- [IAP TCP 轉發設定](https://cloud.google.com/iap/docs/using-tcp-forwarding)

---

**最後更新**: 2026-01-17

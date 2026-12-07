---
title: "Podman-Compose 堆疊開機自啟 SOP（systemd oneshot service）"
date: 2026-12-07
description: 用系統級 systemd oneshot service 讓 podman-compose 堆疊開機自動啟動——以 LiteLLM 堆疊的 litellm-compose.service 為實例，解析運作原理並提供在另一台機器仿做的完整步驟、service 檔模板與常見坑。
tags: [podman, podman-compose, systemd, litellm, autostart, linux, sop]
---

# Podman-Compose 堆疊開機自啟 SOP（systemd oneshot service）

容器本身預設不會開機自啟。要讓 podman-compose 堆疊（例如 LiteLLM + Postgres + Redis）在開機時自動拉起，正確做法是建一個**系統級 systemd oneshot service**，在開機時執行 `podman-compose up -d`。本文以 RedHat9 VM 上實定的 `litellm-compose.service` 為實例，解析機制並提供在另一台機器仿做的完整 SOP。

## 一、機制解析：litellm-compose.service 如何運作

開機時的觸發鏈：

```
開機 → systemd 進入 multi-user.target
        ↓
      litellm-compose.service 被觸發（enable 時已建軟鏈）
        ↓
      等 network-online.target（網路就緒）
        ↓
      ExecStart: podman-compose -f docker-compose.yml up -d
        ↓
      容器全部起來，service 標記為 active (exited)
```

五個關鍵設計：

| 機制 | 作用 | 為什麼重要 |
|---|---|---|
| 系統級 service（`/etc/systemd/system/`） | 以 root 執行 | rootful podman，不需用戶登入 / linger |
| `WantedBy=multi-user.target` + `systemctl enable` | 開機自動觸發 | enable 會在 `multi-user.target.wants/` 建軟鏈，systemd 據此開機啟動 |
| `After=network-online.target` | 等網路就緒才啟動 | 容器可能需要拉圖 / 連 DB |
| `Type=oneshot` + `RemainAfterExit=yes` | 跑一次 `up -d` 後保持 active 狀態 | 讓 systemd 持續「記住」堆疊，關機時能跑 `ExecStop`（`down`）乾淨收尾 |
| `podman-compose up -d` | 讀 compose 檔建立 + 啟動所有容器 | 這才是真正拉起容器的動作 |

> **重要觀念**：開機自啟**不是**靠容器 restart policy（LiteLLM/DB 容器是 `no`），而是靠這個 systemd oneshot 服務在開機時跑 `up -d`。容器當機不會自動重啟，但下次開機會被這個服務帶回來。

## 二、現行 service 檔（實例）

`/etc/systemd/system/litellm-compose.service`：

```ini
[Unit]
Description=LiteLLM stack (podman-compose @ /root/ai/litellm)
Wants=network-online.target
After=network-online.target podman.socket

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/root/ai/litellm
ExecStart=/usr/local/bin/podman-compose -f docker-compose.yml up -d
ExecStop=/usr/local/bin/podman-compose -f docker-compose.yml down
TimeoutStartSec=600
TimeoutStopSec=120

[Install]
WantedBy=multi-user.target
```

> 注：`After=podman.socket` 但 podman.socket 實際是 disabled——`After=` 只排順序不要求依賴，所以無影響，可留可刪。

## 三、SOP：在另一台機器仿做

### 前置需求

```bash
# 1. root 權限
# 2. podman（rootful 可用）
podman --version          # 來源機是 5.8.2
# 3. podman-compose（來源機是 pip 裝的 1.6.0）
pip3 install podman-compose   # 或 dnf install podman-compose（若有包）
podman-compose --version
# 4. 堆疊的 docker-compose.yml 已就位（例：/opt/mystack/docker-compose.yml）
```

### 步驟 1：建立 systemd service 檔

編輯 `/etc/systemd/system/<名稱>-compose.service`（把 `<名稱>`、路徑換成你的堆疊）：

```ini
[Unit]
Description=MyStack (podman-compose @ /opt/mystack)
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/opt/mystack
ExecStart=/usr/local/bin/podman-compose -f docker-compose.yml up -d
ExecStop=/usr/local/bin/podman-compose -f docker-compose.yml down
TimeoutStartSec=600
TimeoutStopSec=120

[Install]
WantedBy=multi-user.target
```

> ⚠️ `ExecStart` / `ExecStop` 的 podman-compose 路徑要用**絕對路徑**（`which podman-compose` 確認，來源機是 `/usr/local/bin/podman-compose`）。systemd 不讀你的 shell PATH。

### 步驟 2：reload + enable + 啟動

```bash
sudo systemctl daemon-reload
sudo systemctl enable mystack-compose.service    # 建開機自啟軟鏈
sudo systemctl start mystack-compose.service     # 立即啟動（不用等重開機）
```

### 步驟 3：驗證

```bash
# 服務狀態（應顯示 active (exited)）
systemctl status mystack-compose.service

# 容器都起來了
sudo podman ps

# 開機自啟軟鏈存在
ls -la /etc/systemd/system/multi-user.target.wants/ | grep mystack

# 最終確認：重開機測試
sudo reboot
# 重開機後：
systemctl status mystack-compose.service   # 應 active
sudo podman ps                              # 容器應 Up
```

## 四、注意事項 / 常見坑

| 項目 | 說明 |
|---|---|
| rootful vs rootless | 本 SOP 是 rootful（系統 service，root 執行）。若目標機用 rootless podman，要改用用戶級 service（`~/.config/systemd/user/`）+ `loginctl enable-linger <user>`，否則沒登入不會自啟 |
| podman-compose 路徑 | 必用絕對路徑；pip 裝的話通常在 `/usr/local/bin/` |
| SELinux volume 標籤 | compose 的 volumes 要帶 `:z`，否則 SELinux 環境容器讀不到掛載檔 |
| 鏡像需可拉取 | `up -d` 若鏡像不在本機需能 pull；離線環境先 `podman load` 或先手動 pull |
| restart policy 是另一回事 | 此機制只保證「開機啟動」；要「當機自動重啟」需另設容器 `--restart=always` 或啟用 `podman-restart.service` |
| 網路時序 | `After=network-online.target` 確保網路就緒；若堆疊依賴本機其他服務，再加 `After=` |
| compose 檔裡的 environment | 若 compose 用 `${VAR}` 引用環境變數，systemd 啟動時沒有你的 shell 環境——要把變數寫進 compose 檔、用 `Environment=`、或 `EnvironmentFile=` |

## 五、與來源機現況對照

| 項目 | 來源機值 |
|---|---|
| service 檔 | `/etc/systemd/system/litellm-compose.service` |
| 工作目錄 | `/root/ai/litellm` |
| podman-compose | `/usr/local/bin/podman-compose`（pip 1.6.0） |
| podman | 5.8.2 |
| enable 軟鏈 | `/etc/systemd/system/multi-user.target.wants/litellm-compose.service` |
| 實證 | 開機 2026-12-05 09:17:34 自動執行，active (exited) |

## 六、延伸：與容器 restart policy 的分工

開機自啟（本文）與當機重啟是兩層機制，可並存：

- **開機自啟**：systemd oneshot service 跑 `up -d`（本文主題）。
- **當機重啟**：容器 `--restart=always` + `podman-restart.service`（開機時 `podman start --all --filter should-start-on-boot=true`）。

來源機現況：compose 堆疊用 systemd service 開機自啟；`podman-restart.service` 是 disabled，所以容器當機不會自動拉起，只靠下次開機。若需要當機自動重啟，可額外啟用 `podman-restart.service` 或把容器 restart policy 設為 `always`。

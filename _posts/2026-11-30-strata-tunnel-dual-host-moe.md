---
title: "Strata-Tunnel 專案解析：把 Qwen MoE 切成兩張卡跑的雙機橋接器"
date: 2026-11-30
description: Strata-Tunnel 把 48 層 MoE 模型切段常駐兩台 Windows CUDA 電腦，SHM 進出、TCP 過橋，附完整同值性驗證與實測數據的早期開源專案。
tags: [Strata, 本地推理, MoE, CUDA, Qwen, GitHub專案解析]
image: /assets/images/strata-tunnel/logo.png
---

# Strata-Tunnel 專案解析：把 Qwen MoE 切成兩張卡跑的雙機橋接器

![Strata-Tunnel logo](/assets/images/strata-tunnel/logo.png)

[dongzn2017/Strata-Tunnel](https://github.com/dongzn2017/Strata-Tunnel) 是一個上線不到 48 小時的 Python/C++ 專案：把一個 Strata MoE 模型**按層切成兩段**，分別常駐在兩台 Windows CUDA 13+ 電腦上，用共享記憶體接駁、再用 TCP 跨機傳遞層間激活與驗證結果，最後在主機端暴露一個 OpenAI 相容 API。實測基線組合是 RTX 5070 12 GB + 64 GB RAM（主機）與 RTX 3060 12 GB + 32 GB RAM（從機），也就是「一張新卡帶一張舊卡」這種多數人手邊真的有的拼裝配置。

以 2026-11-30 當日 GitHub API 驗證的基本盤：

| 項目 | 資料 |
| --- | --- |
| 授權 | MIT（打補丁的 Strata 程式碼另附上游 MIT 聲明） |
| 語言 | Python + C++（C17）+ PowerShell/CMD 腳本 |
| 星數 / 分支 | 6 / 0（專案於 2026-11-29 建立，還在曝光初期） |
| 貢獻者 | 1 人（dongzn2017，10 次 commit） |
| 版本節奏 | v0.1.0（11-29）→ v0.2.0（11-30 上午）→ v0.2.1（11-30 晚間），一天兩發 |
| 上游依賴 | 釘選 [Strata](https://github.com/Niko1221/Strata) v0.2.23 @ `4560d03`，橋接協定 v9 |
| 附帶資產 | 10 個 Strata 補丁檔、監控儀表板、同值參考（parity reference）、一鍵體檢腳本 |

它的上游 Strata（49,381 顆星、MIT 授權）主打「任何消費級硬體跑 Qwen3.8-Flash-Next」，而 Strata-Tunnel 回答的是下一個問題：**當單張消費卡的顯示記憶體和記憶體都不夠時，能不能把兩台機器縫成一台用？** 作者給出的答案是「可以，而且每一步都要能被驗證」。

![RTX 5070 + RTX 3060 雙機實測（YouTube 影片縮圖，中英雙語字幕）](/assets/images/strata-tunnel/demo-thumb.jpg)

## 它解決的問題：單卡裝不下，多卡不同型

Qwen3.8-Flash-Next 這類 MoE 模型的專家權重動輒數百 GiB。Strata 引擎本身的策略是把「熱」專家放顯示記憶體、「冷」專家常駐主記憶體，單機就跑得動；但當顯示記憶體視窗、KV 快取和專家快取要同時擠在一張 12 GB 卡上時，瓶頸就來了。Strata-Tunnel 的做法是把 48 層 transformer 從某一層（`cut`）切開：

- **主機（head）**負責第 0 層到第 `cut-1` 層，連同這段自己的 KV 與專家快取；
- **從機（tail）**負責第 `cut` 層到最後一層，同樣自持本段的 KV 與專家；
- 兩端引擎只跟**本機共享記憶體**說話，由 `strata_bridge.exe` 把激活幀透過一條 IPv4 TCP 連線送到對端。

切點、兩端專家數、記憶體預算全部參數化，任意兩張不同規格的 CUDA 13+ 卡都能透過 `tunnel-doctor.py` 自動算出推薦值——這是它和「雙同規卡 NVLink 平行」思路最大的差異：**它專為不對稱硬體設計**。

## 核心架構：SHM 進出、TCP 過橋、協定 v9

資料流是一條三段式管線：

```
[主機 strata.exe] ←共用記憶體→ [主機 strata_bridge] ←TCP:55009→ [從機 bridge] ←共用記憶體→ [從機 strata.exe]
```

從 `shm_channel.hpp` 可以直接讀出橋接協定的骨架：

| 參數 | 值 | 意義 |
| --- | --- | --- |
| magic / version | `0x31544853` / **9** | 幀頭校驗，版本不符直接拒絕 |
| 單一緩衝容量 | 96 MiB | 每個命名共享記憶體映射 |
| 驗證視窗上限 | 8 行 | 投機解碼一次最多驗證的行數 |
| 預填充塊上限 | 2,048 行 | 批次預填充的單幀規模 |
| 幀逾時 / 啟動逾時 | 120 s / 600 s | 慢磁碟、長載入的保护欄 |
| 命名空間 | `Local\StrataTunnel-v9-<id>` | 每次運行獨立，四條 TX/RX 映射 |

每行的激活幀大小由模型幾何決定：驗證器每行傳 `(hc × n_embd + n_embd + hc)` 個 float，Qwen3.8-Flash-Next 的 `hc=4`、`n_embd=2560`，正好是 **51,216 bytes**。序列化生成一次傳一行；投機解碼傳一個驗證視窗；批次預填充傳殘差塊（512 位置的塊會連同每格輸入 token ID 一起送，兩端各自核對位置並確認已提交的長度）。橋接器**只複製幀、不計算任何層**，角色極度單薄——這是刻意的：計算全在兩顆真實引擎進程裡，同值性才有保證。

專家排名的關鍵在補丁：`patches/` 目錄收了 9 個 Strata v0.2.22 補丁加一個 v0.2.23 worker 補丁，把「以本段層範圍限定專家排名與記憶體切割」（`--cache-scope stage` / `--memory-scope stage`）這類能力打進上游引擎。構建時 `build-shm-engine.cmd` 套用補丁編譯釘選的 checkout，預設產出 SM120（RTX 5070/5090）引擎，也可以按卡傳參：`build-shm-engine.cmd sm86`（RTX 3060/3090）、`sm89`（RTX 4090/4080）、`sm80`（A100），產物落在 `artifacts\shm-engine-sm<NN>`。

## 一鍵體檢與自動配參：`tunnel-doctor.py`

雙機部署最怕「兩端各測各的、湊一起才炸」。這個專案把前置檢查收整成一支腳本：

```bat
rem 對接真實兩台機器，直接產生配置模板
python tunnel-doctor.py --connection .local\connection.json ^
  --head-model-root "D:\Models\Qwen-Q4-v31" --tail-model-root "C:\Models\Qwen-Q4-v31" ^
  --write-config .local\tunnel.json

rem 既有配置覆檢（唯讀體檢 + 端到端橋接埠探針）
python tunnel-doctor.py --config .local\tunnel.json

rem 離線估算任意雙卡組合（例如 RTX 4090 24G/64G + RTX 3060 12G/32G）
python tunnel-doctor.py --simulate --quant q4_k_xl ^
  --head-vram-gib 22.5 --head-ram-gib 56 --tail-vram-gib 11.5 --tail-ram-gib 26 --show-template
```

它會自動偵測兩端 Python、SSH/SFTP、`bridge_port` 端到端 TCP 連通與 RTT、CUDA 13+ 驅動與 cuBLAS DLL、兩端即時剩餘顯示記憶體/記憶體與模型資產，然後**直接算出推薦的 `cut`、`head_experts`、`tail_experts`、`head_ram_gib`、`tail_ram_gib`**，輸出多檔預填充模式對照表和可直接使用的 `tunnel.json` 模板。`--simulate` 讓你還沒湊齊機器就能先評估「我那張 4090 加一張 3060 能切幾層」。

## 常駐雙機 OpenAI 相容 API

部署完成後，只在主機跑一支 `run-tunnel.cmd`，它會經 SSH/SFTP 把引擎、橋接器、專家設定檔同步到從機的 `C:\Strata-Tunnel\resident\`（同雜湊檔自動複用），拉起從機 worker，等兩端專家全駐留確認後輸出 `Dual API ready`。API 監聽 `127.0.0.1:8080/v1`，支援 chat completions、SSE 串流、tool calls 與 `image_url` data URL；LAN 用戶端（Open WebUI、Agent、MCP 工具）靠 Windows `netsh` 埠轉接入駐：

```powershell
netsh interface portproxy add v4tov4 listenaddress=192.168.50.10 listenport=8081 connectaddress=127.0.0.1 connectport=8080
New-NetFirewallRule -DisplayName 'Strata-Tunnel API' -Direction Inbound -Action Allow -Protocol TCP -LocalAddress 192.168.50.10 -LocalPort 8081 -RemoteAddress 192.168.50.30
```

主要啟動參數（CLI 優先於 JSON）：

| 參數 | 意義 |
| --- | --- |
| `--cut N` | 分給從機的起始層號（範圍 `2 .. layers-1`），任意雙卡按顯示記憶體/記憶體自由切層 |
| `--context N` / `--kv-format` / `--kv-resident` | 上下文長度（預設 131072）與 KV 格式、顯示記憶體 KV 視窗 |
| `--prefill-batch N` | 0 走序列路徑，2–2048 走分塊管線；塊越大臨時顯示記憶體與單幀越大 |
| `--vision` / `--no-vision` | 開關圖片輸入（圖像編碼在主机 CPU 上執行） |
| `--drafting off\|dflash2` + `--draft-conf N` | 文字解碼是否啟用草稿驗證，預設置信度門檻 0.7 |
| `--head-experts N` / `--tail-experts N` | 兩端常駐顯示記憶體的專家數（上限已放到本段全部專家） |
| `--head-ram-gib N` / `--tail-ram-gib N` | 兩端專家權重的記憶體預算，啟動時檢查本段所有專家常駐 |

舊版 5070 + 3060 配置不填 `cut` 與 `model` 時自動沿用 31/17 切層與 `2048 + DFlash2` 實測預設（主機 1,280 顯示記憶體專家 / 44 GiB 記憶體，從機 2,112 / 22 GiB；`512` 以下不開草稿則為 1,880 / 2,150）。

配置檔本體（`examples/tunnel.example.json` 節錄）把模型幾何、切層與兩端路徑全部解耦：

```json
{
  "schema_version": 2,
  "bridge_port": 55009,
  "cut": 31,
  "context": 131072,
  "kv_format": "k8v4",
  "kv_resident": 32768,
  "prefill_batch": 2048,
  "drafting": "off",
  "head_experts": 1280,
  "tail_experts": 2112,
  "head_ram_gib": 44,
  "tail_ram_gib": 22,
  "model": {
    "id": "qwen3.8-flash-next-q4-k-xl-v31-q8-0-dual-vision",
    "layers": 48,
    "experts_per_layer": 512,
    "hc": 4,
    "n_embd": 2560
  }
}
```

設定檔結構已預留 `"platform": "linux"` 與 `"backend": "basalt"` 欄位，Linux 節點與 Basalt 容器是掛號中的下一步。

## 獨立監控儀表板

`monitor.py` + `monitor-dashboard.html` 是一套唯讀監控，監聽獨立的 8765 埠，與推理 API、層間 TCP 各自分開。瀏覽器打開就能看到兩端顯示記憶體、記憶體、Prefill、Cached prefix、First token、Decode 速度、Drafts accepted 與 **Expert file reads** 計數器。採集從機狀態直接複用啟動用的那條 SSH（`--ssh-connection`），管理機要看就把 `--bind` 改管理網 IP 加 `--allow-client`，或純直連場景在兩端各起監視器用 `--peer` 聚合。其中 Expert file reads 是全專案最重要的一個數：**正常跑推理時它必須是 0 B**——出現讀檔就代表有專家沒駐留、正在從磁碟拖權重。

## 官方實測數據（含作者自陳的限制）

這個專案最硬核的部分是 README 裡一整套附測量條件的數據。以下逐項整理，作者自己標明的「這不是什麼」也原樣保留。

### 1. 正確性錨點：同值性驗證

所有速度宣稱都掛在一個 32/32 的錨點上。2026-11-27 在單張 RTX 5070 上做同卡切分檢查：14 個輸入 token，不分段引擎與 `--layer-split 24` 分段引擎各跑一次，**32 個輸出 token ID 完全一致**。接著本地 SHM 雙真實 worker（同一張卡兩個進程）也是 32/32，橋接器轉發 45 個位置共 2,304,720 bytes 激活（45 × 51,216）。再跨到真的兩張卡：2026-11-29 直連 1 Gbps LAN，5070 跑第 0–23 層、3060 跑第 24–47 層，45 次交接、2,304,720 bytes，32 個輸出對上不分段參考全部吻合，TTFT 3.13 s、7.07 tok/s。傳輸層單獨用探針量了 128 樣本：**P50 0.629 ms、P95 0.662 ms** 端到端 RTT。

作者註明：短提示解碼檢查不是速度測量；本地 SHM 測試是序列單行中繼，不是常駐聊天服務。

### 2. 跨機速度：雙機 vs 單機

UD-Q4_K_XL v31 全模型 32/16 切層、1,024 上下文、k8v4、不開草稿：兩端各 1,700 專家槽、記憶體預算主機 44 GiB / 從機 22 GiB。**跨機解碼 23.55 tok/s，單張 5070 只有 7.41 tok/s**，雙方 Expert file reads 均為 0。這是全案最有說服力的一組數：12 GB + 12 GB 兩台拼裝機跑大 MoE 模型，解碼吞吐是單張 5070 的 3.2 倍。

完整常駐（`--expert-slots 2400 --resident-gib 25`）的短測：5070 把 5.95 GiB 專家放顯示記憶體、16.54 GiB 放記憶體；3060 為 5.95 + 18.40 GiB；TTFT 6.85 s、17.85 tok/s。

### 3. 長請求與長上下文找回

31/17 切層、131,072 上下文 k8v4（32,768 顯示記憶體 KV 視窗）下，一條 8,192 token 聊天提示（medium 思考強度、3,072 token 思考預算）**首字 301.75 秒**，生成 14,844 token（含 437 思考 token）在 EOS 停止，**解碼平均 29.21 tok/s**，零專家讀檔。另有 33,792 與 109,231 token 的合成找回提示，首字分別 97.0 秒與 319.4 秒，各自從輸入深處正確找回三個指定值，且都超出 32,768 顯示記憶體 KV 視窗仍維持零讀檔。作者註明這些時間不含進程啟動與模型載入。

### 4. 批次預填充的 TTFT 階梯

同一條 8,192 輸入、32 輸出的文字基準，在固定 Q4_K_XL 雙機組上：

| prefill 塊 | 首字時間 | 對序列版的一致性 |
| --- | ---: | --- |
| 序列（0） | 347.5 s | 基準 |
| 64 行 | 98.3 s | — |
| 256 行 | 38.2 s | 32 個 token ID 全中 |
| 512 行 | 24.5 s | 512 行版對中 29 個位置 |

每輪双方 Expert file reads 皆為 0。作者的調校順序很務實：先測冷首字、再驗全駐留（`Resident expert layout failed` 就調專家數或騰記憶體）、最後才測續算與 DFlash2，且提醒 2048 初始化爆顯示記憶體時優先減顯示記憶體專家數。

### 5. 投機解碼跨機驗證

DFlash2（主機起草、兩端目標層驗證）與 MTP 都在 308 token 程式碼提示上對上序列目標的 128 個輸出 ID、零讀檔。單輪測速：不開草稿 18.21 tok/s、DFlash2 21.78、MTP 22.10。作者坦白記了一筆失敗：**兩行合併驗證器（joint verifier）兩種草稿器都在第 97 個 token 分岔**，因此啟用的是按組分開驗證的 `--spec-split` 路徑。

### 6. 消融實驗：stage 範圍切割值多少

在單卡本地 SHM 上做的兩組對照實驗（RTX 5070、IQ3_XXS、24/24 切層、10 GiB 專家記憶體預算，每列三次取中位數），量化了補丁的貢獻：

| 處理 | tok/s | TTFT (s) | 檔案 MB/token | 兩端就緒後新增顯示記憶體 (MiB) |
| --- | ---: | ---: | ---: | ---: |
| 快取：全域排名、128 槽 | 4.83 | 3.18 | 708.7 | 未取樣 |
| 快取：本段排名、128 槽 | 7.40 | 1.76 | 368.7 | 未取樣 |
| 記憶體：本段排名、完整分配、128 槽 | 7.46 | 1.81 | 368.7 | 10,277 |
| 記憶體：本段排名、裁剪分配、128 槽 | 7.42 | 1.80 | 368.7 | 6,574 |
| 記憶體：本段排名、裁剪分配、640 槽 | **9.15** | **1.54** | **256.9** | 9,169 |

本段排名把「非本段專家」的 GPU 條目從 164、常駐條目從 5,258 直接歸零；裁剪分配讓兩顆 worker 的記憶體區合計少 3,707 MiB。從 4.83 到 9.15 tok/s，幾乎翻倍。

### 7. 反面教材：冷專家池跨機外掛

專案還收了一個**沒有獲勝**的實驗：把 IQ3_XXS 排名最低的 5,246 個專家（9.999 GiB）搬到 3060 上用 LAN 服務，5070 保留 2,583 個 GPU 槽、把釘住的專家記憶體從 41.88 降到 31.88 GiB。結果全常駐的 5070 單機跑 18.90 tok/s，冷專家池方案只有 **5.20 tok/s**，生成 ID 從第 2 個位置就開始不同。作者把這組敗績完整貼在 README——「把專家分散到第二台機器」和「把層切到第二台機器」是兩回事，後者每次交接只過一條激活，前者每層都要跨機撈路由結果。

## 資產驗證與安全設計

專案對「跑錯版本的模型產出看不出來的錯」這個 MoE 雙機最大風險下了重注：

- **SHA-256 全鏈校驗**：Engram/PLE 表固定 54,400,261,312 bytes 並驗證雜湊後寫入本機回執（`<table>.verified.json`，記錄 bytes、小寫 sha256 與修改時間）；視覺投影器同樣固定雜湊；`prepare-tunnel-assets.py` 產生原生 pack 與引擎要求的本機回執，啟動器核對模型版本與分片大小。
- **對照參考檔**：`references/iq3-xxs-v31-greedy.json` 記錄模型版本、生成輸入與預期輸出，每次跨機執行都拿去對齊不分段基準。
- **全駐留閘門**：啟動時檢查本段所有專家都已落在顯示記憶體或記憶體，跑完請求核對 Expert file reads 為 0 B。
- **網路邊界**：API 預設只聽回環；埠轉發自帶 firewall 白名單但不加認證，文件明講靠私網限制來源；SSH 用已驗證的 ED25519 主機金鑰 + `StrictHostKeyChecking=yes`；監控走管理網路並用 `--allow-client` 限源。
- **直連選項**：專用網線時主機 `10.77.0.1/30`、從機 `10.77.0.2/30`、不設閘道，1 Gbps 與 2.5 Gbps 網卡用同一套 TCP 橋接。

磁碟需求每機至少約 166 GB（154 GiB）給 GGUF 分片與 Engram，另留 pack 與暫存空間。

## 設計哲學：可證偽的本地推理

翻完整個 repo，這個專案的性格很清楚：**每個效能數字都附測量日期、機型、切層、KV 設定與作者自己劃的限制線**。「這是短提示解碼檢查，不是速度宣稱」「Prompt 攝入仍是每往返一位置」「冷專家池在位置 2 就分岔」——這種寫法在近兩年的本地推理專案裡不多見。工程面上它把三個原則做成了產品約束：

1. **同值性優先**：任何架構（同卡切、SHM 雙進程、跨機 TCP）都要先對上不分段參考的輸出 ID，才輪到速度。
2. **參數與程式碼解耦**：切層、幾何、KV、專家配比從腳本抽到 `tunnel.json` v2，任意雙卡靠體檢腳本自動生成，不假設人人都是 5070 + 3060。
3. **可觀測即正確性**：Expert file reads、Cached prefix、Drafts accepted 這些計數器不是裝飾，是「配置有沒有真的生效」的判據——文件反覆強調「設定本身不能證明放置位置，要看 effective 欄位和引擎日誌」。

## 適用場景

- **手邊有一新一舊兩張 NVIDIA 卡**、想跑動單卡載不進的 MoE 模型（尤其是 Qwen3.8-Flash-Next 系）；
- 需要在 Windows 內網架一台**常駐 OpenAI 相容端點**給 Open WebUI / Agent / MCP 用戶端用，且接受首字延遲以換取長上下文與吞吐；
- 對**結果可驗證性**有硬性要求（輸出 ID 對齊、零讀檔核對），不想把雙機推理想像成黑盒；
- 想研究「層切分 vs 專家外掛」的成本結構——repo 裡的取勝路徑與失敗實驗都是現成教材。

比較不適合：想要低首字延遲的即時應用（8K prompt 冷首字數分鐘起跳）、非 CUDA 13+ 環境、以及希望現成二進位免編譯的人——目前要自己備齊 VS 2022 Build Tools、CMake、Ninja、CUDA 13 Toolkit 從釘選源碼構建。另外要把橋接給其他推理引擎用，得自己為它的層邊界、激活佈局與狀態提交邏輯寫 adapter。

## 生態與現況

- 上游 [Niko1221/Strata](https://github.com/Niko1221/Strata)：49,381 星、MIT，Windows/Linux 一鍵安裝的消費級 MoE 推理引擎；Strata-Tunnel 釘選其 v0.2.23，並備有整套 v0.2.22 歷史補丁可追溯優化軌跡。
- 本專案本身極年輕：建立於 2026-11-29，48 小時內三個版本，單一維護者、10 次 commit，issue 區還是空的。6 顆星與其技術完成度明顯不成比例，屬於值得追蹤的早期專案。
- 作者另發表了[中文圖文拆解與線上可玩演示](https://www.parisberries.com/zh-hans/articles/strata-tunnel-dual-host-2026-11-30/)、[英文版](https://www.parisberries.com/en/articles/strata-tunnel-dual-host-2026-11-30/)，以及 [RTX 5070 + RTX 3060 雙機實測影片](https://youtu.be/OzyuzYeT3lU)（中英雙語字幕）。
- 待觀察：Linux/Basalt worker 僅在設定欄位預留、尚未落地；批次預填充超過 512 行的顯示記憶體壓力； joint 驗證器的分岔問題；以及單一維護者的 bus factor。

## 方法說明

本文由 GitHub API（repo metadata、releases、contributors）與 repo 原始檔（README.md、docs/deployment.md、`shm_channel.hpp` 等源碼常量、範例設定檔）於 2026-11-30 驗證整理；星數、版本與日期皆為當日即時查詢結果，文中所有效能數據均引自作者在 README 公開發布的報告（含 artifacts JSON 連結），測量條件與作者自陳限制一併保留。圖片取自 repo 內 logo 與 YouTube 官方縮圖，已本地化存放於 `/assets/images/strata-tunnel/`。

## 延伸閱讀

- 本機部署：[上游 Strata 官方倉庫](https://github.com/Niko1221/Strata)
- 雙機部署指南：[docs/deployment.md](https://github.com/dongzn2017/Strata-Tunnel/blob/main/docs/deployment.md)
- 單機測試協議（中文）：[SINGLE-GPU-TEST.zh-CN.md](https://github.com/dongzn2017/Strata-Tunnel/blob/main/SINGLE-GPU-TEST.zh-CN.md)

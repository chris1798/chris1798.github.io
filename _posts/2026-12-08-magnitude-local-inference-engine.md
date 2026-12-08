---
title: "Magnitude 專案解析：把稀疏 MoE 攤到 GPU、RAM、SSD 的開源推論引擎"
date: 2026-12-08
description: "Magnitude 以 Rust 撰寫、Apache 2.0 授權，把大型稀疏 MoE 模型分層攤到 GPU VRAM、系統 RAM 與 NVMe SSD，讓日常 Mac 與 PC 也能跑，並一鍵接上 Pi、OpenCode、Hermes、Codex 等 agent。本文解析其分層預取機制、官方基準數據、硬體矩陣與 API。"
tags: [magnitude, local-ai, inference, moe, rust, gguf, llm, opensource]
---

# Magnitude 專案解析：把稀疏 MoE 攤到 GPU、RAM、SSD 的開源推論引擎

**[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** 是一個以 Rust 撰寫、Apache 2.0 授權的開源推論引擎，口號是「用你已經有的硬體，跑強的開放模型」：把模型分層攤到 **GPU VRAM、系統 RAM 與 SSD**，讓日常的 Mac 與 PC（Apple Silicon、NVIDIA、AMD、Intel，甚至只有 CPU）都能執行大型開放權重模型，並一鍵接上你已在用的 agent。

| 項目 | 值（2026-12-08 經 GitHub API 驗證） |
|---|---|
| 語言／授權 | Rust／Apache License 2.0 |
| Stars / Forks / Open issues | 12,475 / 1,051 / 77 |
| 建立時間 | 2026-06-12（約半年） |
| 最新 release | `@magnitudedev/cli@0.3.20`（2026-12-08） |
| 官方網站 | [magnitude.dev](https://magnitude.dev) ｜ [docs.magnitude.dev](https://docs.magnitude.dev) |

發布節奏是它最直觀的名片：0.3.15 → 0.3.20 共 6 個版本落在 12-03 至 12-08 六天內，每個 release 附 31 個平台資產（macOS/Windows/Linux × x64/ARM64 的 CLI、ACN 元件與 only 變體）。核心貢獻者只有兩人——anerli（2,176 commits）與 thrgreenwald（1,518），加上 release bot；半年衝到 12.4k stars。

## 核心機制：分層串流稀疏 MoE

這是 Magnitude 能在一般硬體上跑大模型的關鍵，也值得完整拆開。

### 前提：大型開放模型多為「超稀疏 MoE」

當今大型開放模型多為**超稀疏 MoE（Mixture-of-Experts）**：模型被切成數百個小部件（experts），每個 token 只激活約 **5%**。絕大部分參數在單次推理中根本用不到——只要能「用到時再載入」，就能用遠小於模型總大小的記憶體跑它。

### 三層分佈 + 預測預取

![Magnitude 分層預取示意](/assets/images/magnitude/tiering.png)

| 層級 | 放什麼 |
|---|---|
| **GPU VRAM** | 共用層（shared layers）＋ 最常用的 experts |
| **系統 RAM** | 次一層、較高頻的 experts |
| **NVMe SSD** | 其餘 experts |

每個 token 生成時，Magnitude 會**預測並預取**接下來要用的 experts，沿 SSD → RAM → VRAM 提前往上搬，趕在 GPU 需要之前就位。於是「VRAM＋RAM＋SSD」的總量構成模型的實際可用容量。

三個常被忽略的工程細節（均出自官方 FAQ）：

- SSD 串流是**純讀取**（read-only），對快閃磨損為零；
- 採**直接未快取讀取**（direct uncached reads）而非作業系統磁碟置換；
- session 閒置時**動態縮小 KV 記憶體**，避免拖慢整台電腦；並發 agents 共用 prefix 快取。

### 為什麼宣稱比其他本地引擎快

其他引擎多半綁「一套通用 kernels」，因為逐模型逐晶片手工調優成本太高。Magnitude 的差異化（官方自述口徑）：

1. **核心自動調優**：下載模型時，直接在你實際的晶片上編譯、最佳化 kernels；
2. **推測解碼配對**：為每個模型配對最適合的 speculative decoding drafter；
3. **預測預取**：提前從 RAM／SSD 預取將被串流的 experts。

## 官方基準數據（連測量條件一起看）

![Magnitude vs Ollama 官方基準](/assets/images/magnitude/bench-ollama.svg)

官方 vs Ollama 對比圖（repo 內 `assets/benchmarks/ollama-dark.svg`）的數據與條件：

| 平台 | prefill | decode | 對照組 |
|---|---|---|---|
| Mac（M4 Pro 48 GB） | **1.32×** | **2.19×** | Ollama（MLX） |
| NVIDIA（DGX Spark） | **1.34×** | **2.17×** | Ollama（llama.cpp） |

測量條件（圖內原文）：**11 個熱門本地模型的平均值、4-bit 量化、64k context、有啟用推測解碼**。這是廠商自測口徑，換模型、換量化或關掉 spec decoding 都會變，引用時請連條件一起引。

![Magnitude machines 基準圖](/assets/images/magnitude/bench-machines.svg)

另一張 machines 圖（[官方基準頁](https://magnitude.dev/benchmarks)）以 **Qwen 3.8 Flash Next** 與 **DeepSeek V4.1 Flash** 為測試模型，比較 Mac mini M5 Pro、RTX 3090、DGX Spark、RTX 5090 四種機器的 decode 速度，並展示「48 GB 內建 SSD」對「＋64 GB 系統 RAM＋PCIe SSD」的分層配置差異——這張圖的意涵正是本專案的存在理由：RAM 與 SSD 是 VRAM 的延伸，不是備援。

## 硬體支援矩陣

出自 `docs/hardware.mdx`：

| 機器 | 推論支援 |
|---|---|
| Apple Silicon Mac | Metal GPU 加速（隨 macOS，免另裝工具包） |
| Intel Mac | 僅 CPU |
| Windows x64 | CPU、NVIDIA CUDA（**Ampere 世代 onward**，RTX 30／A100＋）、或 Vulkan GPU |
| Linux x64／ARM64 | CPU、NVIDIA CUDA、或 Vulkan GPU（Vulkan 1.1＋） |

三個容易踩的點：

- **不用 ROCm**：AMD／Intel GPU 走 Vulkan 路徑；NVIDIA 只需裝驅動、不必裝 CUDA toolkit（`nvidia-smi` 看得到卡即可）。
- **獨顯記憶體與 RAM 是分開的**：64 GB RAM＋8 GB GPU 就是 8 GB VRAM，不是 72 GB。
- **Mac 上的 Docker 跑不了 GPU**：容器在 Linux VM 裡碰不到 Apple GPU，只能 CPU；要 GPU 速度請用 macOS 桌面版。Docker 內 NVIDIA 走 NVIDIA Container Toolkit，AMD／Intel 走 Vulkan。

## 模型管理：家族制 + 就地跑既有 GGUF

出自 `docs/models.mdx`：

- **來源**：Hugging Face 的 GGUF——官方推薦、受支援家族的**任何 quant 或 fine-tune**、以及既有的本地 GGUF 檔。家族清單見 [magnitude.dev/models](https://magnitude.dev/models) 或 `magnitude models families`。
- **就地執行**：LM Studio、Ollama、llama.cpp 或 HF cache 已下載的 GGUF 會被直接找到、**原地載入不複製**（Settings → Storage → Model locations 指定掃描資料夾）；跑不了的就列入「Doesn't run in Magnitude yet」。
- **量化速度預覽**：每個 quant 顯示預估速度、大小、以及「多少進 VRAM／RAM／從 SSD 串流」，Best 標記官方選定的量化；速度是「長 agent 對話」的估計值，不是你的任務基準。
- **生命週期**：agent 請求會自動載入所指模型；一小時無請求或系統缺記憶體時自動卸載。gated 模型在提示內登入 Hugging Face 接受條款後下載。
- 推薦清單附「Only models from US developers」過濾選項。

## API 與 agent 整合

**本機端點**全部相對 `http://127.0.0.1:10100`（出自 `docs/api/endpoints.mdx`）：

| 方法 | 路徑 | 用途 |
|---|---|---|
| GET | `/health` | 服務就緒回 200 |
| GET | `/inference/v1/models` | 列出可推論模型 |
| POST | `/inference/v1/chat/completions` | OpenAI Chat Completions（JSON／串流） |
| POST | `/inference/v1/responses` | OpenAI Responses |
| POST | `/inference/anthropic/v1/messages` | Anthropic Messages（`max_tokens` 必填） |
| POST | `/inference/anthropic/v1/messages/count_tokens` | Anthropic 格式 input token 計數 |

OpenAI 與 **Anthropic 雙相容**是它與多數本地引擎的差異點——Claude Code 類工具可以直接指向它：

```sh
curl http://127.0.0.1:10100/inference/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model": "MODEL_ID",
       "messages": [{"role": "user", "content": "一句話解釋 prompt caching。"}],
       "max_tokens": 256}'
```

**一鍵連接 8 個 agent**：Pi、OpenCode、**Hermes**、OpenClaw、Codex、Claude Code、Oh My Pi、Cline（出自 `docs/integrations/overview.mdx`）。桌面的 Connections 頁點 Connect、選模型、複製顯示的指令貼進終端機即完成配置；純 CLI 環境則顯示 **Copy setup prompt**——把那段提示詞貼給你的 agent，讓它自我配置。終端等價指令：

```sh
magnitude connections connect HARNESS --set-model MODEL_ID
```

兩個語意細節：Connected 只代表「配置存在且有效」，**不代表模型已載入或請求成功**；使用期間 Magnitude 要保持執行。跨機器／容器／WSL 存取則啟用 Network access，用伺服器位址＋API key（SSH tunnel 與 WSL 鏡像網路可續用本機端點）。

![Magnitude 生態系](/assets/images/magnitude/ecosystem.png)

## 安裝方式

**桌面安裝程式**（一般用戶）：

- **macOS**：Apple silicon／Intel（.dmg）
- **Windows**：x64（.exe）
- **Linux x64／ARM64**：.deb、.rpm、.pkg.tar.zst（pacman）

**僅 CLI**（架伺服器）：

```sh
curl -fsSL https://magnitude.dev/install.sh | sh     # macOS / Linux
irm https://magnitude.dev/install.ps1 | iex          # Windows PowerShell
```

另有 **Docker** 容器安裝（文件見 docs.magnitude.dev/installation/docker）。疑難排障從 `magnitude status`（或 Settings → General → Status）起跳，它會區分服務啟動、模型載入與下載三個階段；注意桌面版與 `magnitude serve` 是**單實佔**，同時跑會互斥等待。

##  repo 結構與團隊現況

Rust monorepo（7,251 個 tree entries）：`inference/` 是推論核心（4,500＋檔案），`packages/` 下 33 個子套件——除了 `providers`、`sdk`、`skills`，還包含 `agent`、`harness`、`harness-connections`、`acn`／`icn`（元件通訊協定）、`ripgrep`、`shell-classifier`、`vcs` 等 **agent harness 生態組件**：repo 本身就帶著一整套「agent 連本地模型」的基礎設施，這解釋了為什麼 Connections 能一鍵配置 8 種 agent。

## 適合誰

- 想在**本機**跑大型開放模型、不想付 API token 成本的個人與團隊。
- 硬體是「日常 Mac／PC」（VRAM 塞不下整個模型），但 RAM＋SSD 夠大，願意用分層串流換容量。
- 需要**並發多 agents**、共用 prefix 快取的工作流；或已用 Pi／OpenCode／Hermes／Codex／Claude Code 之一，想換在地模型後端。
- 重視**隱私**（prompt／模型不出機器、下載後可離線）與**開源授權**（Apache 2.0）的用戶。
- 已有 LM Studio／Ollama 模型庫的人：它可以就地吃既有 GGUF，不必重下載。

不適合或需先評估的：需要 AMD ROCm 或低於 Ampere 的 NVIDIA 卡（走 Vulkan，支援度依 repo 文件為準）；期望官方第三方基準背書的人（vs Ollama 數字是廠方自測）；以及想在 Mac 上用 Docker 拿 GPU 加速的人（容器只能 CPU）。

## 小結

Magnitude 用「分層串流稀疏 MoE＋核心自動調優＋expert 預取」這組合，把「模型必須塞進 VRAM」的既有假設打破，讓一般消費級硬體也能跑大型開放模型；OpenAI／Anthropic 雙相容 API 與 8 種 agent 的一鍵 Connections，則讓它的定位不只是引擎，而是「本地模型的 agent 接入口」。數字面記得：1.3×／2.2× 是廠方在特定條件下的自測，你的模型與量化不一定重演——但「RAM＋SSD 當 VRAM 延伸」這個方向，正在從概念變成可日常使用的工具。

## 方法說明

本文數據於 2026-12-08 驗證：repo 統計（stars 12,475、forks 1,051、open issues 77、建倉 2026-06-12、Apache-2.0、Rust）與 release 節奏（0.3.15–0.3.20，12-03 至 12-08）取自 GitHub REST API；release 資產數取自 releases API。機制、FAQ、硬體矩陣、模型管理、API 端點與 Connections 語意分別取自 repo `README.md` 與 `docs/`（introduction、hardware、models、faq、api/endpoints、integrations/overview、troubleshooting）原文；基準數字取自 repo 內 `assets/benchmarks/ollama-dark.svg` 圖內文字（含測量條件原文），machines 圖的機器清單取自 README 圖註，其 decode 速度數值未在 SVG 文字層出現、本文不引用具體數字。vs Ollama 倍數與「比其它引擎快」均屬**官方自測口徑**，本篇未複測。分層示意圖與生態圖：tiering.png 為本文依官方 FAQ 文字繪製；ecosystem.png、bench-*.svg 下載自 repo 後本地託管。

- 官方網站：[magnitude.dev](https://magnitude.dev)
- 文件：[docs.magnitude.dev](https://docs.magnitude.dev)
- 模型清單：[magnitude.dev/models](https://magnitude.dev/models)
- 基準測試：[magnitude.dev/benchmarks](https://magnitude.dev/benchmarks)
- GitHub：[github.com/magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

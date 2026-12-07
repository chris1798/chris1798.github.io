---
title: "Magnitude：把大模型攤到 GPU、RAM、SSD 的開源本地推論引擎"
date: 2026-12-07
description: "Magnitude 是用 Rust 撰寫的開源推論引擎，把模型分層攤到 GPU VRAM、系統 RAM 與 NVMe SSD，讓一般 Mac 與 PC 也能跑大型稀疏 MoE 模型。解析其分層串流、expert 預取、核心自動調優等技術與安裝方式。"
tags: [magnitude, local-ai, inference, moe, rust, gguf, llm, opensource]
---

# Magnitude：把大模型攤到 GPU、RAM、SSD 的開源本地推論引擎

## 這是什麼

**Magnitude** 是一個開源的本地推論引擎（inference engine），以 Rust 撰寫、採 Apache 2.0 授權。核心口號是「用你已經有的硬體，跑強的開放模型」——把模型分層攤到 **GPU VRAM、系統 RAM 與 SSD**，讓日常的 Mac 與 PC（Apple Silicon、NVIDIA、AMD、Intel，甚至只有 CPU）都能執行大型開放權重模型，並一鍵接上你已在用的 agent。

| 項目 | 值 |
|---|---|
| 語言 | Rust |
| 授權 | Apache License 2.0 |
| Stars / Forks | 11.3k / 871（2026-12） |
| 建立時間 | 2026-06-12 |
| 最新 release | CLI `@magnitudedev/cli@0.3.19`（2026-12-06） |
| 官方網站 | magnitude.dev ｜ docs.magnitude.dev |

## 核心亮點

- **用整台機器**：從 RAM 與 SSD 串流 experts，不只靠 GPU VRAM。
- **針對你的晶片調優**：下載模型時，在你實際的硬體上編譯並最佳化 kernels。
- **開箱即用**：自動設定，無需手動調 flags。
- **為並發 agents 設計**：flexing KV 記憶體與共用 prefix 快取。
- **一鍵連接 agent**：Pi、OpenCode、Hermes、OpenClaw、Codex、Claude Code、Oh My Pi、Cline；其餘透過 OpenAI 相容 API。
- **免費、私有、開源**：無 token 成本，prompt／檔案／模型不離開你的機器。

## 技術核心：分層串流稀疏 MoE

這是 Magnitude 最關鍵的創新，也是它能在一般硬體上跑大模型的原因。

### 前提：大型開放模型多為「超稀疏 MoE」

當今大型開放模型多為**超稀疏 MoE（Mixture-of-Experts）**：模型被切成數百個小部件（稱作 **experts**），但每個 token 只激活約 **5%**。這意味著絕大部分參數在單次推理中根本用不到——只要能「用到時再載入」，就能用遠小於模型總大小的記憶體跑它。

### 三層分佈 + 預測預取

Magnitude 把模型分成三層：

| 層級 | 放什麼 |
|---|---|
| **GPU VRAM** | 共用層（shared layers）+ 最常用的 experts |
| **系統 RAM** | 次一層、較高頻的 experts |
| **NVMe SSD** | 其餘 experts |

每個 token 生成時，Magnitude 會**預測並預取**（prefetch）接下來要用的 experts，沿着 **SSD → RAM → VRAM** 提前往上搬，趕在 GPU 需要之前就位。如此就能用「VRAM + RAM + SSD」的總量去跑一個 VRAM 裝不下的模型。

> SSD 串流是**純讀取**（read-only），對快閃磨損為零；且採**直接未快取讀取**（direct uncached reads）而非作業系統磁碟置換， session 閒置時會動態縮小 KV 記憶體，避免拖慢整台電腦。

## 為什麼比其他本地引擎快

其他引擎多半綁「一套通用 kernels」，因為逐模型逐晶片手工調優成本太高。Magnitude 的差異化：

1. **核心自動調優**：下載模型時，直接在你實際的晶片上自動編譯、最佳化 kernels。
2. **推測解碼drafter配對**：為每個模型配對最適合的 speculative decoding drafter。
3. **預測預取**：提前從 RAM／SSD 預取將被串流的 experts。

官方基準測試（[magnitude.dev/benchmarks](https://magnitude.dev/benchmarks)）以 **Qwen 3.8 Flash Next** 與 **DeepSeek V4.1 Flash** 為測試模型，橫跨 **Mac mini M5 Pro、RTX 3090、DGX Spark、RTX 5090** 等平台比較 decode 速度。

## 硬體需求

- **GPU**：任何 Apple Silicon、NVIDIA、AMD、Intel GPU；或完全只有 CPU。
- **系統**：macOS、Linux、Windows（桌面 app、headless CLI、或 Docker）。
- **VRAM**：至少得裝得下模型的「活躍 experts」；越多 experts 能快取在 VRAM／RAM 就越快。
- **SSD**：較快的 NVMe（如 PCIe 5.0）能加速溢出到磁碟的部分。
- Magnitude 會**profile 你的機器**，在下載前推薦最適合的模型。

## 支援的模型

任何來自 Hugging Face 的 **GGUF** 模型（含 fine-tunes 與他人的 quant），只要屬於受支援的模型家族。Magnitude 為每個熱門開放權重家族編寫最佳化 kernels，包含可從 RAM／SSD 串流的稀疏 MoE。推薦清單見 [magnitude.dev/models](https://magnitude.dev/models)。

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

另有 **Docker** 容器安裝（見 docs.magnitude.dev/installation/docker）。

## Agent 整合

一鍵連接：**Pi、OpenCode、Hermes、OpenClaw、Codex、Claude Code、Oh My Pi、Cline**。任何其他工具可透過 **OpenAI 相容 API** 接入——這也代表它能直接當 LiteLLM／Open WebUI 等生態的後端模型來源。

## 適合誰

- 想在**本機**跑大型開放模型、不想付 API token 成本的個人。
- 硬體是「日常 Mac／PC」（VRAM 不夠塞下整個模型），但希望靠 RAM＋SSD 分層把大模型跑起來。
- 需要**並發多 agents**、共用 prefix 快取的工作流。
- 重視**隱私**（prompt／模型不出機器）與**開源授權**（Apache 2.0）的用戶。

## 小結

Magnitude 用「分層串流稀疏 MoE + 核心自動調優 + expert 預取」這組合，把「模型必須塞進 VRAM」的既有假設打破，讓一般消費級硬體也能跑大型開放模型。對地端推論、隱私優先、多 agent 並發的場景，值得一試。

- 官方網站：[magnitude.dev](https://magnitude.dev)
- 文件：[docs.magnitude.dev](https://docs.magnitude.dev)
- 模型清單：[magnitude.dev/models](https://magnitude.dev/models)
- 基準測試：[magnitude.dev/benchmarks](https://magnitude.dev/benchmarks)
- GitHub：[github.com/magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

---
title: "seppia 專案解析：bare-metal C++/CUDA 推論——讓 1M context 與 700+ tok/s 塞進單張 24 GiB GPU"
date: 2026-12-08
description: "seppia 是 Sfumato AI 以 C++20/CUDA 撰寫的單一二進位 LLM 推論引擎，zero Python，宣稱在單張 24 GiB GPU 上以 SealKV 壓縮與 host-RAM PLE 映射跑出 Qwen4-35B-A3B 的 1M context 與 717.9 tok/s 即時對話。本文解析其技術棧、官方基準、BUSL-1.1 授權細節與適用邊界。"
tags: [seppia, local-ai, inference, cuda, moe, rust-free, gguf, llm, opensource]
---

# seppia 專案解析：bare-metal C++/CUDA 推論——讓 1M context 與 700+ tok/s 塞進單張 24 GiB GPU

**[sfumato-ai/seppia](https://github.com/sfumato-ai/seppia)** 是一個以 C++20 與 CUDA 撰寫的**單一二進位** LLM 推論引擎口號：「你不需要 3 萬美元資料中心 GPU，也不需要 Python 堆疊，就能以硬體速度跑前沿 MoE。」支援 Qwen4-35B-A3B（GGUF／Safetensors／原生 EXL3）與 Inkling-2-Mini，宣稱單張 24 GiB GPU 上容納 1,048,576 tokens 原生 context。授權是 **BUSL-1.1**（每版發布四年後自動轉 Apache-2.0）——嚴格說不是 OSI 開源，細節見下文授權節。

| 項目 | 值（2026-12-08 經 GitHub API 驗證） |
|---|---|
| 語言／授權 | C++／BUSL-1.1（4 年後轉 Apache-2.0） |
| Stars / Forks / Open issues | 221 / 30 / 5 |
| 建立時間 | 2026-12-02（僅 6 天） |
| 最新版本 | v0.6.3（2026-12-08；v0.2.0→v0.6.3 六個版本落在七天內） |
| 核心貢獻者 | FrancescoSaverioZuppichini（175 commits，同時是官方基準資料集 llm-serving-bench 的作者） |
| 姊妹專案 | [sfumato-ai/tela](https://github.com/sfumato-ai/tela)（MiniMax-H3 同款 bare-metal 引擎） |

README 頂部還有一段自述插曲：「Anthropic has banned us for developing this, so we are now using Gemini Neon」，附帳號停用郵件截圖——帶有明顯的行銷色彩，閱讀時請自行折價；本文只談可驗證的技術事實。

## 核心機制拆解

![seppia 資料流架構](/assets/images/seppia/architecture.png)

### 1. Zero Python、zero 外部依賴

單一執行檔搞定 serve／bench／ppl／validate／warmup／suffix-build／doctor 全部子命令。HTTP、JSON、logging、UTF-8、影像解碼、結構化輸出全部 vendored（cpp-httplib、nlohmann/json、spdlog、utf8proc、libwebp、XGrammar），安裝沒有 Python 環境問題。每個 sm_86／sm_89 kernel 都以 `cuobjdump` 驗證零暫存器溢出（STACK:0 LOCAL:0）——這種工程紀律在一個六天大的專案裡少見。

### 2. PLE n-gram 表：0.00 GiB VRAM 的 20.5B 參數

Qwen4-35B-A3B 帶了一張 20.5B 參數的逐層 n-gram embedding 表（GGUF shard 2，11 GB）。seppia 不把它搬進 VRAM，而是以**唯讀 hugepage mmap** 映射進宿主 RAM（零啟動複製），活躍列經 PCIe 串流、藏在 layer 0 計算背後，宣稱 GPU 成本僅 0.005 ms／層。這是「模型 31 GB、VRAM 只要 24 GiB」能成立的第一個支柱。

### 3. SealKV：trellis 編碼的 KV 壓縮

未壓縮 KV 快取在 1M tokens 前早就爆掉 24 GiB。seppia 實作了 TurboQuant 與 trellis-coded 的 [SealKV](https://arxiv.org/abs/2612.02036)（zero-spill CUDA kernels），官方格式對照表（Inkling-2-Mini、dense=int8、對比未量化 BF16）：

| 格式 | Bits/值 | KV VRAM @1M | 4K Mean KL ↓ | Top-1 Match ↑ | Spec Violations |
|---|---:|---:|---:|---:|---:|
| `k8v4` | 6.06 | 12.13 GiB | 0.003474 | 94.12% | — |
| `tq4` | 4.06 | 8.13 GiB | 0.002057 | 97.06% | 1 |
| **`seal2`** | **2.41** | **4.82 GiB** | **0.004645** | **97.06%** | **0** |

`seal2` 把 1M tokens 的 full-attention KV 壓到 4.82 GiB 且推測驗證零違規（0 violations 代表與 BF16 greedy token 完全一致）。另有彈性 CUDA VMM `--kv-grow`（預設開）：開機只實體化 16K tokens、隨 prompt 增長以 8K slabs 擴充，不用搬虛擬指標或重捕獲 CUDA graphs。

### 4. 三種 speculative drafter + agent 語料自建

- **Native MTP**：直接讀 Qwen4 GGUF 內建 `blk.40` MTP，零下載，adaptive tau=0.65/max=6，RTX 4090 上 HumanEval 786.8 tok/s。
- **DFlash2**：754 MB 預訓練 block-diffusion drafter（RadixArk），代碼任務最高 906.6 tok/s。
- **DSpark**（hybrid）：Inkling-2-Mini 的原生輕量 drafter。
- **suffix-build**：從本地 OpenCode／Claude Code 歷史清洗（scrub）後建 Tier-2 suffix 語料（`--from opencode --since 90d`），把「你的 agent 日常輸出」變成 draft 來源——這是它對 agentic 工作流的獨特設計。

### 5. 低 VRAM：12／16 GiB 卡跑得動

`--vram-budget auto` 啟動 on-device **per-expert GPU LRU slot 快取**：每層 256 experts 常駐 2 MiB hugepage pinned RAM，hot experts 留在 VRAM slot 池；LRU 准入、淘汰、slot 重映射、miss 填充 100% 在 CUDA graph 內 GPU 端執行，零 CPU sync，且宣稱 bit-exact logits（18/18 top-1、KL=0）。RTX 3090 實測 16 GiB 上限下 DFlash2 仍有 470.9 tok/s（128K ctx、hit rate 95.3–97.6%）；12 GiB 下 280.9 tok/s。

### 6. 結構化輸出預設開啟

vendored XGrammar + zero-spill GPU logit bitmask kernel，OpenAI `response_format`（json_object／json_schema，含 enum、$ref、anyOf、pattern 等）**預設強制**；`<think>` 區段不受約束、結束後才 grammar enforcement，推測驗證維持活躍（受約束 553.9 vs 不受約束 565.5 tok/s，開銷約 2%）。

## 官方基準數據（全部連條件引用）

![seppia vs SGLang（H200）](/assets/images/seppia/fig_seppia_vs_sglang.png)

![RTX 4090 引擎對比](/assets/images/seppia/fig_qwen4_4090_competitors.png)

![RTX 3090 引擎對比](/assets/images/seppia/fig_qwen4_3090_competitors.png)

全部數字出自 repo 的 `benchmark/metrics.json`（canonical runs）與 `Francesco/llm-serving-bench v3.3`：同一份 UD-IQ4_XS GGUF、`temperature=0.0`、vision tower OFF、相同未計時 warmup、cold prefill 0% prefix cache。重點摘錄：

**RTX 4090（sm_89）**

| 模式 | KV／ctx | All Short+Code | code (HE) | 4K Prefill |
|---|---|---:|---:|---:|
| Plain | int8／262K | 244.4 | 245.1 | 18,463 tok/s |
| Native MTP | int8／262K | 474.1 | 786.8 | 17,925 tok/s |
| DFlash2 | int8／262K | 542.0 | **894.6** | 18,080 tok/s |
| DFlash2 | seal2／1M | **545.3** | 878.9 | 17,716 tok/s |

即時對話實錄（README 頭圖 GIF 的錄製畫面）：1M ctx + DFlash2 + CUDA W4A8 Vision 合計 19.8 GiB VRAM，7,618 tokens／10.70 s＝**717.9 tok/s**、TTFT 91 ms；512K 深度解碼仍有 476.7 tok/s；1M needle recall 2/2（25% 與 75% 深度）。warm boot 3.7 s。

**RTX 3090（sm_86、300 W）**：Plain 156.8 → MTP 301.6 → DFlash2（seal2/512K）**362.0** tok/s；HE 最高 606.4。同卡對照：**llama.cpp b12977 只有 101.8**（4K prefill 2,525 vs seppia 7,976）；Strata 0.1.76 MTP 231.0。

**跨引擎備註**：vLLM 0.34.0 與 SGLang 1.0.0 在 24 GiB 上直接 N/A——vLLM 拒收 2-shard Qwen4 GGUF（ValueError），兩者跑 Safetensors 都要求 ≥32 GB VRAM 且沒有 0-GiB host-RAM PLE offload。取樣條件（T=1.0、p=0.95、k=20）下 seppia DFlash2 510.5 tok/s（code 906.6）vs Strata 296.0；224K follow-up turn 的 median TTFT **0.024 s vs Strata 1.791 s（74.6×）**。

**更高精度量化**：UD-Q4_K_XL（33.8 GiB、2 shards）靠 `--kv-grow` 自動塞進單張 24 GiB：4090 上 DFlash2 greedy 462.4 tok/s（Strata MTP 282.3），每層 241/256 experts 常駐（99.7% hit）。

**Inkling-2-Mini**（NVFP4+MXFP8）：4090 上 DFlash2 translation 361.8 tok/s（4.69×）、math 430.5（5.37×）；1M ctx + int8 vision 合計 22.4 GiB，802K 深度仍有 108.5 tok/s；plain seal2 可達 1,400,000 tokens／23.4 GiB。

必須強調：這些是**廠方自測**口徑（雖然基準方法公開可重現——`seppia bench` 與 `benchmark/bench.py` 都在 repo 裡），換模型、換量化、換 sampling 參數都會变；本文未複測。

## API 與 agent 整合

`seppia serve` 一個 port 同時提供：

- **OpenAI 相容**：`/v1/chat/completions`、`/v1/responses`（JSON／SSE 串流）
- **Anthropic 相容**：`/v1/messages`（Claude Code／Anthropic SDK 直接指向）
- **內建 chat UI**：`http://127.0.0.1:8003` 開頁即用

安全設計值得稱道（預設無認證，`--host` 非 loopback 即成開放推論伺服器）：`--api-key`／`--api-key-file`（避免進 process list 與 shell history）／`SEPPIA_API_KEY` 三種來源；key 比對不做早期退出、不寫入 log；空值 fail-closed 而非靜默停用；缺／錯 key 回 401 + `WWW-Authenticate: Bearer`；`/`（static chat UI）與 `/health` 保持無 key 可達；非 loopback 綁定無 key 時啟動告警。

Agent 向工具：`warmup --preset opencode --kv-disk auto` 把 OpenCode 系統+工具 prefix 預熱並 park 到 NVMe（0.97 s prefill → 0.40 s Turn-1 TTFT）；`suffix-build` 自建 suffix 語料；`doctor --json` 巡檢 GPU、sidecars、KV 磁碟快取與本地 agent 歷史。

## 安裝與建置

```bash
# Linux（x86_64）
curl -fsSL https://raw.githubusercontent.com/sfumato-ai/seppia/main/install.sh | sh
# Windows（x86_64，PowerShell）
irm https://raw.githubusercontent.com/sfumato-ai/seppia/main/install.ps1 | iex
```

預建 release 是 sm_86（3090）／sm_89（4090）／sm_120（5090／PRO 6000）multi-arch fatbins，分 `cu134`（CUDA 13.0+ 驅動、L2 cache hints）與 `cu128`（12.8+ 驅動 fallback）兩種 build，安裝器會 inspect `nvidia-smi` 自動挑選。環境變數：`SEPPIA_CUDA`、`SEPPIA_VERSION`、`SEPPIA_INSTALL_DIR`。原始碼建置需 CMake 3.28+、Ninja、C++20 編譯器與 CUDA Toolkit 12.4+（sm_120a 需 12.8+、L2 hints 需 13.4+）：

```bash
git clone https://github.com/sfumato-ai/seppia.git && cd seppia
cmake --preset sm89 && cmake --build --preset sm89 -j   # presets: sm86/sm89/sm120
```

模型下載（Qwen4-35B-A3B UD-IQ4_XS，31 GB：shard 1 權重 20 GB + shard 2 n-gram 表 11 GB，兩 shard 須放同一資料夾）：

```bash
hf download unsloth/Qwen4-35B-A3B-GGUF --include "*UD-IQ4_XS*" --local-dir ./Qwen4-35B-A3B/UD-IQ4_XS
hf download RadixArk/Qwen4-35B-A3B-Dflash2 --local-dir ./Qwen4-35B-A3B/DFlash2   # 754 MB，可選

# 1M context + DFlash2
seppia serve ./Qwen4-35B-A3B/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf \
  --drafter dflash2 --drafter-path ./Qwen4-35B-A3B/DFlash2 \
  --quant kv=seal2 --embed-host --ctx 1048576 --port 8003
```

## 授權細節：BUSL-1.1 到底開不放開

這是選用前必讀的一節（README「License」原文重點）：

- **BUSL-1.1**（Business Source License），By ScrapeGraphAI Inc.（Sfumato AI），**每版發布四年後自動轉 Apache-2.0**。
- **免費範圍**：個人、學術／非營利研究、**任何組織的非生產評估與基準測試**，以及 **Total Finances < USD $1,000,000**（合併 TTM/FY 總營收、累計外部融資或年度營運預算）的個人經營者與公司——**含生產使用與嵌入自有應用**；成長超過 $1M 有 **60 天寬限期**。
- **需要商業授權**：Total Finances ≥ $1M 的組織用於生產、替 ≥$1M 實體做白牌／受管託管、或與 Sfumato AI 競爭的通用託管推論 API。
- **模型權重不在授權範圍**：Qwen4-35B-A3B、Inkling-2-Mini、DFlash2、社群 quants 各自遵循其上游授權。
- 外部 PR 須簽 Sfumato AI CLA。

白話：對個人與中小團隊（<$1M）它與開源無異；對大型企業它是「四年開源延遲＋商業授權」的常见 BUSL 套路。GitHub 顯示 license「Other/NOASSERTION」正因為 BUSL 不在 OSI 清單裡。

## 適合誰

- 手上有 **RTX 3090／4090（或 Blackwell）**、想在本機跑 Qwen4-35B-A3B／Inkling-2-Mini 大型 MoE 且要吃**超長 context**（1M）的人。
- 嫌 Python 堆疊難伺候、要**單一執行檔部署**的場景（無驅動依賴之外的任何 runtime）。
- **agentic 工作流**使用者：Anthropic 相容端點直接餵 Claude Code 類工具、suffix-build 吃本地 agent 歷史、warmup 預熱 OpenCode prefix、結構化輸出預設開。
- 12／16 GiB 舊卡用戶：per-expert LRU 快取讓 UD-IQ4_XS 在 128K ctx 下仍可用。

不適合或需先評估：

- **≥$1M 的組織要生產使用**：需商業授權（或等四年轉 Apache-2.0，但只對旧版本成立）。
- 非 NVIDIA GPU：prebuilt 與 kernels 綁 CUDA sm_86/89/120，AMD／Intel 不在支援範圍（依 repo 文件為準）。
- 只想跑一般小模型（7–14B）：llama.cpp／Ollama／Strata 已足够，seppia 的 SealKV／PLE 工程是為 35B MoE + 1M ctx 設計的。
- 生產環境穩定性要求高者：README 自己掛著「Super early beta」警告，CLI 可能 breaking change，且專案只有六天大、單核心開發者。

## 小結

seppia 的價值主張很集中：**把「24 GiB 消費卡跑前沿 MoE」的天花板往上推**——PLE 表住宿主 RAM、SealKV 把 1M context 的 KV 壓到 4.82 GiB、三種 drafter 把 decode 推到 700–900 tok/s、LRU expert 快取把下限壓到 12 GiB。基準方法公開、kernel 紀律扎實、安全預設認真，是近期少見「工程先於行銷」的消費級推論引擎；但 BUSL-1.1 授權、六天大的專案成熟度與「Anthropic 封號」式行銷語言，都提醒引用時保持折價。對個人與 <$1M 團隊的本地長context agentic 工作流，它可能是當前最值得試的選項之一。

## 方法說明

本文數據於 2026-12-08 驗證：repo 統計（stars 221、forks 30、open issues 5、建倉 2026-12-02、BUSL-1.1/NOASSERTION、C++）與 release 節奏（v0.2.0–v0.6.3，12-03 至 12-08）取自 GitHub REST API；貢獻者統計取自 contributors API。技術機制、基準數字、KV 格式表、授權條文分別取自 repo `README.md` 原文（含 `benchmark/metrics.json` 之官方引用）；所有 tok/s、TTFT、VRAM 與倍數均屬**廠方自測口徑**，本篇未複測，引用時請連同其測量條件（UD-IQ4_XS、T=0.0、vision off、llm-serving-bench v3.3 等）一併引用。配圖：architecture.png 為本文依 README 描述繪製；fig_*.png 與 anthropic-ban.jpeg 下載自 repo `docs/assets/` 後本地託管。

- GitHub：[github.com/sfumato-ai/seppia](https://github.com/sfumato-ai/seppia)
- 姊妹專案：[sfumato-ai/tela](https://github.com/sfumato-ai/tela)
- SealKV 論文：[arXiv:2612.02036](https://arxiv.org/abs/2612.02036)
- 官方基準頁與資料集：[Francesco/llm-serving-bench](https://huggingface.co/datasets/Francesco/llm-serving-bench)

---
title: 本週 GitHub 熱門專案 Top 15（2026-12-23）：Rust 工具回歸，Agent 技能仍是主軸
date: 2026-12-23
description: 2026-12-23 當週 GitHub Trending 整理：Rust 編寫的現代 Windows 工作管理員 Argus 以 11,708 本週星奪冠，cinetic 用程式碼導演電影級 launch 影片、mattpocock/skills 總星近 36 萬緊追；本週 4 個 Rust 專案上榜，AI Agent 技能與外掛規範仍占大宗。星數與授權以 2026-12-23 當日 GitHub API 驗證。
tags: [github-trending, weekly, rust, ai-agent, agent-skills, open-source]
categories: [github-trending]
---

本週（2026-12-17～12-23）GitHub Trending 週榜共 16 個專案上榜，我們收錄其中 **15 個**（排除 1 個成人內容聚合專案）。本週最鮮明的兩個趨勢：**Rust 工具鏈大幅回歸**（Argus、rusty-teams、horizon、anarlog 四個 Rust 專案同時上榜），以及 **AI Agent 技能與外掛規範持續是主戰場**（mattpocock/skills、agentic-awesome-skills、gemini-skills、openai/plugins 等）。以下依本週新增星數排序。

## 速覽表

| # | 專案 | 本週 ★ | 總 ★ | 語言 | 授權 | 一句話 |
|---|------|--------|------|------|------|--------|
| 1 | [Ray-lea/Argus](https://github.com/Ray-lea/Argus) | 11,708 | 34,166 | Rust | AGPL-3.0 | 現代、資訊豐富的 Windows 工作管理員 |
| 2 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 8,028 | 11,243 | TypeScript | MIT | 用程式碼導演電影級 launch 影片與動態設計 |
| 3 | [mattpocock/skills](https://github.com/mattpocock/skills) | 7,707 | 355,997 | Shell | MIT | 真工程師用的 Skills，直接來自他的 .agents 目錄 |
| 4 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 7,614 | 22,964 | Python | Apache-2.0 | 自主駕駛駭客代理，面向紅隊測試 |
| 5 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 5,211 | 75,357 | HTML | MIT | 從 vibe coding 到 agentic engineering 的實戰練習 |
| 6 | [openai/plugins](https://github.com/openai/plugins) | 3,920 | 12,901 | JavaScript | — | Codex 官方外掛範例集（plugin.json 規範） |
| 7 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 2,823 | 13,649 | Rust | MIT | 本地優先、開源的 AI 會議筆記本，不需要機器人 |
| 8 | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 2,515 | 54,609 | Python | MIT | 3,913+ 可重用 Agent 技能庫，支援多款編輯器 |
| 9 | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | 2,379 | 7,849 | Python | Apache-2.0 | Gemini API、SDK 與模型互動的技能庫 |
| 10 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | 2,253 | 3,825 | Rust | MIT | 原生 Microsoft Teams 客戶端，支援 Win/Linux/macOS |
| 11 | [horizon-rust/horizon](https://github.com/horizon-rust/horizon) | 2,217 | 15,912 | Rust | 自訂 | Minecraft 用 Rust 從零重寫，可接既有世界 |
| 12 | [commaai/openpilot](https://github.com/commaai/openpilot) | 2,160 | 66,631 | Python | MIT | 機器人作業系統，目前升級 325+ 車款的駕駛輔助 |
| 13 | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 2,103 | 42,940 | Python | MIT | 你的個人交易代理 |
| 14 | [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 1,867 | 16,509 | Python | MIT | AI 驅動的 MCP 網路安全自動化平台 |
| 15 | [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | 1,383 | 12,438 | C++ | MIT | DeepSeek 的 Fire-Flyer 高性能分散式檔案系統 |

> 星數與授權以 2026-12-23 當日 GitHub API 驗證；「本週 ★」取自 GitHub Trending 週榜。

## 重點專案詳解

### 1. Ray-lea/Argus——本週冠軍，Rust 重寫的 Windows 工作管理員

以 **11,708 本週星**奪冠，總星已達 34,166。Argus 是用 Rust 編寫的現代 Windows 工作管理員，介面資訊量大、速度快，取代傳統工作管理員的定位非常明確。AGPL-3.0 授權，若要商用整合需留意 copyleft 條款。

### 2. Leonxlnx/cinetic——程式碼即導演

本週 +8,028 星。cinetic 允許用程式碼導演電影級 launch 影片與動態設計，適合開發者用來為專案製作宣傳素材，也是「程式即設計工具」趨勢的代表。

### 3. mattpocock/skills——總星 355,997 的技能集

本週 +7,707 星，總星近 **36 萬**，是本榜單總星最高的專案。mattpocock（Total TypeScript / AI Hero）直接把自己的 .agents 技能目錄開源，內容是「真工程師」的工作流程技能，而非玩具範例。

### 4. BitterSecurity/Decepticon——自主紅隊代理

本週 +7,614 星。Decepticon 是自主駕駛駭客代理，面向紅隊測試場景。這類專案上榜反映安全工具正朝 Agent 化發展；使用時仍應遵守當地法律與授權範圍。

### 5. shanraisshan/claude-code-best-practice——從 vibe coding 到 agent 化工程

本週 +5,211 星，總星 75,357。內容從「vibe coding」走向 agentic engineering，以 Claude Code 實戰練習為主，適合想系統化提昇 Agent 開發能力的讀者。

## 本週趨勢解讀

- **Rust 回歸桌面與遊戲工具**：Argus（工作管理員）、rusty-teams（Teams 客戶端）、horizon（Minecraft 重寫）、anarlog（AI 會議筆記），四個 Rust 專案同時上榜，顯示 Rust 在原生桌面軟體與遊戲引擎領域的實力持續擴大。
- **Agent 技能與外掛規範持續擴張**：mattpocock/skills、agentic-awesome-skills（3,913+ 技能）、gemini-skills、openai/plugins（Codex plugin.json 規範）、claude-code-best-practice，技能生態已成為多家廠商競爭的入口。
- **基礎設施類專案仍有市場**：deepseek-ai/3FS 是 DeepSeek 自研的高性能分散式檔案系統，與 AI 模型訓練/推論的資料基礎設施直接相關。

## 與你環境的關聯

- **Agent Skills**：mattpocock/skills 與 agentic-awesome-skills 可直接參考技能目錄結構，供你的 Hermes skills 與 Open WebUI 技能整理。
- **本機 Strata 部署**：Argus、rusty-teams 是 Windows 原生工具，若你的主機同時跑多個本機模型（如 glimmer、NemoChonk），這類輕量原生工具的體驗值得參考。
- **LiteLLM / 多模型路由**：gemini-skills 與 openai/plugins 代表各家官方技能/外掛規範，供未來統一模型存取層的設計參考。

---

*資料來源：GitHub Trending（since=weekly，2026-12-23 抓取，兩次抓取筆數與清單一致）＋ GitHub REST API；README 摘要取自各倉庫主分支。*

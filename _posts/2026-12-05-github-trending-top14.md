---
title: 本週 GitHub 熱門專案 Top 14（2026-12-05）：Agent Skills 全面霸榜的一週
date: 2026-12-05
description: 2026-12-05 當週 GitHub Trending 整理：Orca 機器人大軍 14,192 顆星奪冠，Claude-BugHunter 紅隊技能包、obra/superpowers 開發方法論緊跟其後；14 個上榜專案有 11 個與 AI Agent 技能、外掛或執行環境有關，Agent Skills 生態已從「附加功能」變成主戰場。星數與授權以 2026-12-05 當日 GitHub API 驗證。
tags: [github-trending, weekly, ai-agent, agent-skills, open-source]
---

本週（2026-11-29～12-05）GitHub Trending 週榜只有 14 個專案上榜，但結論非常一致：**這是一份「AI Agent 技能與工具鏈」榜單**——14 個專案中有 11 個是 Agent Skills、外掛規範、多 Agent 執行環境或技能市集，連 Anthropic 自己都放下模型、端出形式化數學證明庫。以下依本週新增星數排序。

## 速覽表

| # | 專案 | 本週 ★ | 總 ★ | 語言 | 授權 | 一句話 |
|---|------|--------|------|------|------|--------|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 14,192 | 156,012 | TypeScript | MIT | 用自己的訂閱（Claude Code、Codex 等）跑一整支機器人艦隊 |
| 2 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 10,237 | 35,138 | Python | MIT | Claude Code 紅隊技能包：85 技能、681 種已公開漏洞報告模式 |
| 3 | [obra/superpowers](https://github.com/obra/superpowers) | 6,302 | 332,671 | Shell | MIT | 可組合技能構成的完整軟體開發方法論 |
| 4 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 4,878 | 79,053 | HTML | MIT | 54 種圖表、單一自含 HTML+SVG，無陰影無 Mermaid |
| 5 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 4,778 | 21,991 | Python | MIT | 開源 OpusClip 替代：本地端 AI 剪片 + MCP 伺服器 |
| 6 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 4,623 | 80,572 | Python | MIT | Agent 社群搜尋：Reddit/X/YouTube/HN 等 15+ 來源近 30 天口碑 |
| 7 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 4,253 | 70,891 | Python | Apache-2.0 | 讓所有軟體變成 Agent 原生：CLI-Hub 市集 |
| 8 | [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | 3,284 | 82,350 | TypeScript | 自訂 | Notion + Miro 的下一代開源知識庫 |
| 9 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 3,096 | 132,684 | — | MIT | 各品牌設計系統分析出的 DESIGN.md 合集 |
| 10 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 2,852 | 16,402 | TypeScript | Apache-2.0 | Google Stitch 的 Agent Skills 庫，遵循開放標準 |
| 11 | [p-e-w/heretic](https://github.com/p-e-w/heretic) | 2,043 | 45,422 | Python | AGPL-3.0 | 免訓練修改模型：去審查、去諂媚（**倉庫已存檔**） |
| 12 | [cursor/plugins](https://github.com/cursor/plugins) | 1,666 | 21,569 | TypeScript | — | Cursor 官方外掛規範與官方外掛目錄 |
| 13 | [anthropics/formal-math](https://github.com/anthropics/formal-math) | 757 | 1,874 | Lean | Apache-2.0 | Anthropic 的 Lean 4 形式化數學證明庫 |
| 14 | [yc-software/qm](https://github.com/yc-software/qm) | 436 | 16,238 | TypeScript | MIT | 團隊多人協作 Agent harness，跑在自己的雲端 |

> 星數與授權以 2026-12-05 當日 GitHub API 驗證；「本週 ★」取自 GitHub Trending 週榜。

## Top 10 详解

### 1. stablyai/orca — 用自己的訂閱跑機器人艦隊

本週最大黑馬，單週 +14,192。Orca 允許你用**已有的訂閱**（Claude Code、Codex、Grok 等）同時跑一整隊 coding bots，支援桌面、手機與遠端 runtime。它把「一人開多場 agent 對話」產品化：任務分派、進度追蹤都在一個控制面板上。對訂閱制使用者來說，等於把月費的用量上限壓到最低。

### 2. elementalsouls/Claude-BugHunter — 紅隊技能包

85 個技能、16 個斜線指令、681 種已公開漏洞報告模式（每條都可單獨引用與稽核），涵蓋 24 類核心弱點與企業身分／基礎設施攻擊矩陣，附 engagement 資料夾脚手架與 Burp MCP 整合。上週才創建、本週就衝到 3.5 萬星，安全研究圈對「技能包式攻擊知識封裝」的需求非常直接。

### 3. obra/superpowers — 老將回神，33 萬星

Jesse Vincent（obra）的技能框架本週再衝 6,302 顆。它不是外掛合集，而是一整套**軟體開發方法論**：頭腦風暴→規格→實作→審查→驗證，用可組合技能強制 Agent 照流程走。是 Hermes、Claude Code 等技能生態的事實標準參照點。

### 4. cathrynlavery/diagram-design — 反 Mermaid 聯盟

54 種圖表類型，全部輸出**單一自含 HTML+SVG 檔**，無陰影、無「Mermaid 垃圾」。明確列出支援 Claude Code、Codex、Copilot、Cursor 等。對常畫架構圖的人來說，這是「給 Agent 的畫圖規範」裡目前最完整的一份。

### 5. zhouxiaoka/autoclip — 本地端剪片 + MCP

開源 OpusClip 替代：一個連結或直播串流丟進去，自動剪短影音、上字幕、做封面與標題，適配抖音、小紅書、TikTok、Reels 與 YouTube Shorts。本地端優先、零訂閱，還內建 MCP server 給 Agent 呼叫。中文專案，中文社群支援完整。

### 6. mvanhorn/last30days-skill — 社群口碑雷達

「研究任何主題在 Reddit、X、YouTube、TikTok、HN、Polymarket 等 15+ 來源近 30 天的真實評價」。它回答的是傳統搜尋答不了的問題：「大家實際上怎麼用這個產品？」本週 +4,623，已達 8 萬星。

### 7. HKUDS/CLI-Anything — 讓軟體變成 Agent 原生

港大 HKUDS 的作品，口號是「今天的軟體服務人類，明天的使用者將是 Agent」。把既有軟體包成 CLI 讓 Agent 操作，並推出 **CLI-Hub** 市集（`pip install cli-anything-hub` 後 `cli-hub install <name>`）。思路與 Hermes skills、MCP 互補：技能給流程、CLI 給執行面。

### 8. toeverything/AFFiNE — 知識庫老將

2022 年就開始的老專案，本週再上榜。「Write, Draw and Plan All in Once」——文件、白板、任務三合一，privacy first。適合拿來和 Notion 對照評估。

### 9. VoltAgent/awesome-design-md — 設計系統逆向工程

把熱門品牌的設計系統解析成一份份 `DESIGN.md`，丟進專案裡，coding agent 就能生成風格一致的 UI。13 萬總星的 awesome 系列，本週 +3,096，是「用文件餵設計規範」路線的代表作。

### 10. google-labs-code/stitch-skills — Google 的標準化動作

Google Labs 為 Stitch MCP server 寫的 Agent Skills 庫，遵循 agentskills.io 開放標準，宣稱相容 Antigravity、Claude Code、Codex、Cursor、Copilot 與 OpenCode。意義大於技術：**兩大陣營（Google 的 MCP 系與 Anthropic 的 Skills 系）開始在同一個開放標準上對話**。

## 其餘 4 筆

- **p-e-w/heretic**（本週 +2,043，總 45,422）：免訓練修改模型——去審查、壓制 slop、減少諂媚。注意：**倉庫已存檔**（README 第一行即宣告，見 issue #601），星數仍在漲但程式碼不再維護，採用前請自行 fork。
- **cursor/plugins**（本週 +1,666）：Cursor 官方外掛規範 `​.cursor-plugin/plugin.json` 與官方外掛目錄。外掛規範之爭又添一員。
- **anthropics/formal-math**（本週 +757）：Anthropic 公開發表的 Lean 4 形式化數學證明，每個子目錄是獨立 Lake 專案，遵循 Palomar 提交模板。模型實驗室開始把「可驗證的正確性」當產品發布。
- **yc-software/qm**（本週 +436）：Y Combinator 系的團隊多人 Agent harness，在 Slack 與 web 上跑，部署到自己的雲端、用自己的模型與金鑰。

## 趨勢解讀

1. **Agent Skills 已是主戰場**。14 席中 11 席與技能／外掛／執行環境有關，且第一次出现「平台商直接定義規範」的格局：Anthropic（skills）、Cursor（plugins）、Google（Stitch + agentskills.io 標準）。
2. **「方法論」比「工具」值錢**。superpowers（+6,302）與 diagram-design（+4,878）本質都是「文件化的標準作業流程」，證明 Agent 生態的稀缺資源是流程知識，不是模型算力。
3. **紅隊與安全開始技能化**。Claude-BugHunter 一週兩萬星，攻擊知識正在被打包成可分發、可稽核的技能包——防守方需要對應的 detection skills。
4. **本地端與自帶金鑰是共同口號**。autoclip（local-first、零訂閱）、orca（自帶訂閱）、qm（自己的雲端與金鑰）全部強調不把資料與帳單交給平台。
5. **存檔警訊**。heretic 的星數成長與维护狀態脱鉤，提醒我們：追 trending 也要看 commit 活動，不能只看星。

## 與你環境的關聯

- **`last30days-skill` 你本機已裝**（Hermes research skill `last30days`）——本週榜單第 6 名就是它，功能是把「某產品近 30 天社群實際評價」丟給 Agent 研究。
- **`obra/superpowers` 的方法論**與 Hermes 的 skills 機制同源，其「brainstorm→spec→implement→review」流程可拿來對照你現有的 kanban-worker / review 流程。
- **`diagram-design` 的 54 種圖表規範**可作為你 baoyu-diagram、excalidraw skill 的補強素材，尤其是「單一自含 HTML+SVG」的輸出格式。
- **heretic 已存檔**：若你在找去諂媚／去審查的模型修改工具，先確認維護狀態再引入。

---

*資料來源：[GitHub Trending（本週）](https://github.com/trending?since=weekly) 與 GitHub API，2026-12-05 擷取。*

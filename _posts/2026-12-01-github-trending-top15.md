---
title: "本週 GitHub 熱門 Top 15：Agent Skills 全面爆發——從阿里代碼審查到幫你看著 Apple Watch 的 Face"
date: 2026-12-01
description: 2026-12-01 本週 GitHub Trending Top 15 完整整理：last30days-skill（78k★ 社群情報引擎）、ffmpeg-skill（42 個 FFmpeg 工具給 agent）、Google Stitch Skills、n8n 出品的個人助理 Nod、阿里巴巴開源的 Open Code Review（57k★）、Obsidian 官方 Skills、Meta Astryx 設計系統、Chrome DevTools MCP、Plannotator 代理人類審查層等。本週 15 個上榜項目 13 個跟 AI Agent 相關，Agent Skills 已成為開源生態的標準介面。
tags: [github, trending, ai-agent, agent-skills, mcp, claude-code, codex, cursor, code-review, ffmpeg, obsidian, n8n, weekly]
---

# 本週 GitHub 熱門 Top 15（2026-12-01）

**本週一句話總結：Agent Skills 全面爆發。** 15 個上榜項目裡有 13 個是 AI Agent 生態——skills 套件、agent 審查界面、agent 的電腦。`agentskills.io` 這個開放標準正在變成 AI 界的 npm package，而本週冠軍正是那個「讓 agent 幫你刷 Reddit/X/YouTube 最新情報」的 skill。

排行依本週新增 star 數排序，資料截至 2026-12-01（GitHub Trending 週榜 + GitHub API 查證）。

## 榜單速覽

| # | 專案 | 本週★ | 總★ | 語言 | 授權 | 一句話 |
|---|---|---|---|---|---|---|
| 1 | last30days-skill | +4,887 | 78.4k | Python | MIT | 讓 agent 幫你刷 30 天社群情報 |
| 2 | ffmpeg-skill | +2,904 | 13.1k | Python | MIT | 給 coding agent 一個影片剪輯師 |
| 3 | stitch-skills | +2,555 | 15.0k | TypeScript | Apache-2.0 | Google Stitch 設計技能庫 |
| 4 | n8n-io/nod | +2,264 | 5.7k | TypeScript | Apache-2.0 | n8n 出品、有自己電腦的個人助理 |
| 5 | open-code-review | +1,889 | 57.5k | Go | Apache-2.0 | 阿里巴巴內部 AI 代碼審查開源 |
| 6 | obsidian-skills | +1,722 | 55.4k | Shell | MIT | Obsidian 官方教 agent 用筆記庫 |
| 7 | astryx | +1,655 | 34.2k | TypeScript | MIT | Meta 出品、agent-ready 設計系統 |
| 8 | modern-web-guidance | +1,547 | 12.1k | TypeScript | Apache-2.0 | Chrome 團隊讓 agent 跟上現代網頁實踐 |
| 9 | claude-trading-skills | +1,300 | 9.3k | Python | MIT | 股票投資人的 Claude Code 技能包 |
| 10 | plannotator | +1,258 | 15.9k | TypeScript | Apache-2.0 | 多 agent 工作的人類審查層 |
| 11 | sure | +1,105 | 18.6k | Ruby | AGPL-3.0 | 全民個人理財應用 |
| 12 | chrome-devtools-mcp | +1,006 | 60.0k | TypeScript | Apache-2.0 | Chrome 官方給 agent 的 DevTools |
| 13 | univer | +975 | 32.3k | TypeScript | Apache-2.0 | 自建 AI Office 的文件引擎 |
| 14 | ag-ui | +947 | 22.3k | TypeScript | MIT | Agent 前端互動協議 |
| 15 | HermesEnabler | +259 | 2.7k | Obj-C | MIT | 任何 Apple Watch 啟用愛馬仕錶面 |

---

## 1. mvanhorn/last30days-skill —— 本週冠軍：+4,887★（總 78.4k★）

**「AI agent 主導的搜尋引擎，評分依據是按讚、分享和真金白銀——不是編輯。」**

一個 Agent Skill，讓你的 coding agent（Claude Code / Codex / Cursor / Gemini CLI 等 50+ 支援 agentskills.io 的宿主）對任何主題自動掃描**過去 30 天**的 Reddit、X、YouTube、Hacker News 討論，按互動數據排序後產出「社群真正在聊什麼」的情報報告。v4 管線把多來源交叉比對做成 agent 自主決策，裝法一行：

```bash
npx skills add mvanhorn/last30days-skill -g
```

**適用**：選型調研（新框架風評如何）、競品監控、追蹤快速演化的 AI 生態。這是把「情報分析師」變成 `pip install` 的典範。

## 2. kajisho5/ffmpeg-skill —— +2,904★（總 13.1k★）

給 coding agent 一個**本地影片剪輯師**：42 個 FFmpeg 工具包成 MCP/CLI，agent 剪完還會自己檢查輸出。全程本機、無 API key、純 Python 標準庫，`npx ffmpeg-skill` 安裝。字幕動畫（karaoke）、9:16 裁切、消音段、響度正規化、綠幕合成、防手震、夜景提亮降噪都有案例影片佐證。

**適用**：自動生成短影音、Podcast audiogram、會議錄影精剪——把「講一段話就出一支片」變成常態。

## 3. google-labs-code/stitch-skills —— +2,555★（總 15.0k★）

Google Labs 為其 AI 設計工具 **Stitch** 發布的官方 Agent Skills 庫（design / build / utilities 三個插件群），走 agentskills.io 開放標準，Codex、Antigravity、Gemini CLI、Claude Code、Cursor 都能裝。用 Codex marketplace 一行接上後，agent 就能依 Stitch 的設計語彙產 UI。

## 4. n8n-io/nod —— +2,264★（總 5.7k，成長最快速的新星）

n8n（自動化工具老牌開源專案）出品的**個人助理 App**：它有「自己的電腦和瀏覽器」，會追發票、幫你備會議簡報（讀 Gmail/Calendar/客戶最新動態寫成一頁紙）、代你回信（**發出前一定先問你**）、盯網頁變化。跑在你機器上、模型自選（ChatGPT Plus/Pro 或自備 API key），macOS 14+ 正式、Win11/Linux 預覽。免費開源。

與前面整理的 Herdr（agent 終端執行時）、T3 Code（coding agent 控制面）同屬「agent 基礎設施」光譜，但 Nod 瞄準的是**文書與日常雜務**。

## 5. alibaba/open-code-review —— +1,889★（總 57.5k★，榜內最大體量新面孔）

阿里巴巴把它們**內部官方 AI 代碼審查助手**開源了：兩年服務數萬開發者、找出數百萬個代碼缺陷後才放出。`ocr` CLI 讀 Git diff，把變更檔案送給具備工具調用能力的 agent——它能讀完整檔案、搜尋代碼庫、交叉比對其他變更檔，產出**行級精準**的结构化審查意見，不只是 diff 表面的瑣碎評語。`ocr scan` 更可整檔稽核無 diff 的陌生代碼庫。配一個模型端點即可開跑。

**適用**：PR 審查自動化、接手陌生代碼庫、合規稽核。Go 寫成、Apache-2.0。

## 6. obsidianmd/obsidian-skills —— +1,722★（總 55.4k★）

**Obsidian 官方**釋出的 skills 倉庫：教 agent 正確操作 Obsidian 筆記庫與 Markdown、Canvas 等開放格式。知識管理工作流（agent 讀你的筆記、寫回帶 backlink 的筆記、維護圖譜）正式獲得官方支援。對用 Obsidian + AI 工具的人是必備拼圖。

## 7. meta/astryx —— +1,655★（總 34.2k★）

Meta 開源的設計系統：完全可客製化、**agent-ready**——組件附帶讓 AI 能理解與直接產出的 schema，人給方向、agent 鋪畫面。目標是讓設計系統同時服務工程師和 coding agent 兩類「使用者」。

## 8. GoogleChrome/modern-web-guidance-src —— +1,547★（總 12.1k★）

Chrome 團隊的工程實踐教戰手冊，專為餵給 coding agent 設計：把現代網頁最佳實踐（CSS 新特性、無障礙、效能模式）做成 agent 可載入的指引，解決「LLM 訓練資料過期、寫的網頁還是 2020 年寫法」的問題。

## 9. tradermonty/claude-trading-skills —— +1,300★（總 9.3k★）

股票投資人的 Claude Code 技能包：市場分析、個股研究、交易流程等成套 skills。社群熱度證明「vertical skills（產業技能包）」是 skill 生態的第二波——每個專業領域都在長出自己的技能庫。

## 10. backnotprop/plannotator —— +1,258★（總 15.9k★）

多 agent 時代的**人類審查層**：本地瀏覽器界面，讓你對 agent 的計畫、規格、Markdown、HTML 產物做視覺化標註，審查 diff/PR，把回饋直接送回 agent。支援 Claude Code、Codex、Copilot CLI、Gemini CLI、OpenCode 等，Inbox 功能還支援 Hermes 等個人助理——跟你之前整理的 Herdr、T3 Code 是同一條「人在迴路」防線。

## 其他值得一看（11–15）

- **we-promise/sure**（+1,105★）：AGPL 全民共建的個人理財應用，社群治理實驗。
- **ChromeDevTools/chrome-devtools-mcp**（+1,006★，總 60k）：Chrome 官方 DevTools MCP，瀏覽器調試標準配備。
- **dream-num/univer**（+975★）：自建「AI Office」的表格/文件引擎 SDK。
- **ag-ui-protocol/ag-ui**（+947★）：Agent-前端互動協議，把 agent 事件流接進 UI 的標準。
- **pookjw/HermesEnabler**（+259★）：榜內唯一非 AI 專案——讓任何 Apple Watch 啟用愛馬仕限定錶面，純技術玩物。

## 本週三大趨勢解讀

1. **Agent Skills 成為新套件格式**：榜上 8 個是 skills 庫。agentskills.io 標準 + `npx skills add` 的安裝體驗，正把「提示詞工程」產業化成軟體供應鏈。Google、Chrome、Obsidian、Meta、阿里全部官方下場。
2. **人在迴路工具崛起**：Plannotator（標註回饋）、Nod（動作前先問）、AG-UI（互動協議）——agent 越-autonomous，人類監督界面越值錢。
3. **大廠內部工具外包化**：阿里 open-code-review、Meta astryx、Google stitch-skills——經過數萬工程師內部驗證的工具直接開源，降維打擊社群同類專案。

## 與你环境的關聯

- **last30days-skill 你已經裝了**——本週冠軍就是它，可直接 `/last30days` 用。
- **open-code-review** 可接你的 LiteLLM proxy（配一個模型端點即開跑），幫你值班時预审 PR。
- **plannotator** 支援 Hermes 個人助理整合，值得試。

---

*資料來源：GitHub Trending 週榜（2026-12-01）與 GitHub REST API 逐倉庫查證。*

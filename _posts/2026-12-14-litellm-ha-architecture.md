---
title: "LiteLLM 高可用架構設計:HA、零停機升版與高並發的 DB 與 AP 層規劃"
date: 2026-12-14
description: "LiteLLM Proxy 要同時做到高可用、無 downtime 升版與高並發,核心原則是 AP 層完全無狀態、共享狀態外置(Redis + Postgres)、DB 自帶容錯。本文給出參考架構、AP/DB 分層規劃、滾動升版 SOP 與分階段落地路徑。"
tags: [litellm, llm-gateway, high-availability, postgres, redis, pgbouncer, docker, devops]
---

# LiteLLM 高可用架構設計:HA、零停機升版與高並發的 DB 與 AP 層規劃

把 LiteLLM Proxy 從「單機單容器」推上生產,會同時遇到三個互相牽制的要求:**節點掛了服務不能停(HA)**、**升版不能斷流量(零停機)**、**流量上來要能水平擴(高並發)**。這三者指向同一組設計原則:

1. **AP 層完全無狀態**——任何副本都能服務任何請求,壞了直接丟掉重來。
2. **共享狀態全部外置**——rate limit 計數放 Redis,金鑰/模型/預算/護欄放 Postgres。
3. **DB 自帶容錯**——primary + standby 自動 failover,連線池中介(PgBouncer),migration 可控。

![LiteLLM 高可用參考架構](/assets/images/litellm-ha/architecture.png)

## AP 層規劃

AP 層(application/服務層)的目標是「可拋棄副本」。LiteLLM Proxy 在 DB 模式(`STORE_MODEL_IN_DB=True`)下本來就接近這個形態:virtual keys、模型註冊、預算、guardrails 全在 Postgres,進程內只有路由快取與計數。要補的是以下幾件事:

| 要點 | 做法 | 理由 |
|---|---|---|
| 副本數 | ≥2,跨機或跨 AZ | 單副本 restart/升級即全站中斷 |
| 每副本 worker 數 | 1 worker per instance/pod | LLM 串流是長連線;社群實戰(lo0)採 1 worker/pod,串流超時拉到數千秒,避免多 worker 搶記憶體與串流被砍 |
| 健康探針 | liveness 探 `/health/liveliness`、readiness 探 `/health/readiness`;`/health` 不要當探針 | `/health` 會打上游模型,上游抖動會誤殺還活著的副本(官方 health 文件與社群共識) |
| 金鑰一致性 | 所有副本的 `LITELLM_MASTER_KEY` 與 `LITELLM_SALT_KEY` 必須相同 | Admin session 與 JWT 由 master key 簽名;副本間不一致會出現 A 副本簽發、B 副本驗失敗 |
| Router 設定 | 每模型註冊多個 deployment(多上游/多 region),啟用 cooldown 與 fallback | 單一上游被 rate limit 時自動冷卻切換,而不是整組报错 |
| LB 超時 | idle timeout ≥ 最長串流回應時間 | 預設 60 秒會砍掉長生成;實戰有人設到 6000 秒 |
| 版本釘住 | 每副本明確釘住映像版本檔 | 升版時才控得了「哪些副本跑哪個版」 |

**關於 master key 的兩個地雷**(作者環境實測過):

- v1.104.0(2026-10)起,proxy 在 master key 缺失、空白或等於歷史弱預設值時**拒绝啟動**——舊部署升版若用到弱預設會在开机階段失败,這是刻意的 gate,不是 bug。
- 若未設 `LITELLM_SALT_KEY`,**master key 本身就是 DB 欄位加密金鑰**——直接換掉而不遷移,既存的模型憑證與密文全部讀不回來。正確順序:先 `pg_dump` 備份 → 新舊 key 同時給(`LITELLM_MASTER_KEY`=新、`LITELM_MIGRATE_FROM_MASTER_KEY`=舊)→ 等開機 log 出現 re-encrypt 完成 → 移除遷移變數 → 之後再補設 `LITELLM_SALT_KEY` =current master key,之後輪換 master key 就只是純配置變更。

## DB 層規劃

### 1. Postgres 容錯:消滅 SPOF

單機 Postgres 是整套架構的單點:DB 掛,新請求的驗鑰、模型解析、預算扣記全部停擺(僅靠進程內快取撐一時)。兩條路:

- **受管服務**(RDS/Cloud SQL 之類):內建 standby 與自動 failover,最省事。
- **自建**:Patroni + streaming replication,至少一主一備,自動 failover;搭配 PITR(WAL 歸檔)做備份還原。

### 2. PgBouncer:連線池是第一個瓶頸

LiteLLM 每請求都會讀 keys/模型設定、寫 spend 與 request 記錄。高並發下 Postgres `max_connections` 很快見頂。在 LiteLLM 與 PG 之間放 **PgBouncer(transaction pooling 模式)**,連線配置概念:

```text
副本數 × 每副本 pool size  ≪  PgBouncer default_pool_size × pool 總數  ≤  PG max_connections
```

transaction pooling 下 LiteLLM 側不需要 session 級狀態(它不用 prepared session 級特性),是安全選項。注意 transaction pooling 與 `LISTEN/NOTIFY`、session-level advisory lock 不相容——LiteLLM 的 prisma migration 有 advisory lock,若未來把 migration 改到手動 job 跑,確認該 job 走 session 級連線(一般 PgBouncer 另開一組 pool 即可)。

### 3. 寫入熱點治理

`LiteLLM_SpendLogs` 與 request log 類型的表成長最快(每請求多列)。量大時的三個選項,由輕到重:

1. **分區表**(按月)——保留查詢能力,控管單表體積。
2. **詳細日誌外移**——明細走 OTel/Langfuse/Prometheus,DB 只留預算與金鑰必要的計數列。
3. **關閉非必要寫入**——評估哪些 spend 記錄是你真正需要的。

### 4. Migration 控制:零停機升版的關鍵一環

LiteLLM 啟動時會自動跑 `prisma migrate deploy`,可用 `DISABLE_SCHEMA_UPDATE=true` 關閉。多副本同時啟動時 prisma 的 advisory lock 通常能保安全,但講究控管的標準做法是:

- **升版前**:對 PG 跑一次性 pre-upgrade migration job(或先對單副本升),確認 schema 到位、舊版本副本仍正常。
- **升版中**:新副本啟動時不再搶 migration(要嘛關自動 migration,要嘛接受 lock 保護下的短等待)。
- **紀律**:migration 一律**向後相容**(expand/contract)——先加欄位/表並回填,新舊版本都能跑;刪欄位留到一個大版本。這同時是回滾安全的前提。

### 5. 備份與密鑰

- `pg_dump` + WAL(PITR)或受管服務快照;升版前必做一次。
- **master key 與 salt key 独立備份**:遺失 master key 只是不能簽新 session;遺失 salt key(有設時)則 DB 內欄位密鑰讀不回來,等同模型憑證全滅。

## 零停機升版 SOP

官方 Upgrade Guide 的「zero-downtime upgrades and rollback」流程,展開成可執行步驟:

1. **升前**:`pg_dump` 備份;查 release notes 確認該版 migration 向後相容、有無 master key/加密相關變更;釘住目標版本映像。
2. **pre-migration**(可選但建議):關自動 migration 的話,先跑一次性 migration job。
3. **滾動替換**:LB 後逐台升級——新副本啟動 → **通過 `/health/readiness`** → 接流量 → 舊副本 graceful drain(等串流跑完、preStop sleep 後再關)→ 升下一台。k8s 即 RollingUpdate(`maxSurge=1`、`maxUnavailable=0`)。
4. **canary**(可選):先讓一台新版本接 5–10% 流量,觀察 error rate、延遲、429 比例,再全量。
5. **回滾**:保留 N-1 映像;因 schema 向後相容,降版**不需要**回滾 DB。這是 expand/contract 紀律的直接紅利。

「確認每個新副本通過 readiness 才接流量」是官方升級指南的反覆強調點;LB 健康檢查用 readiness 而非 `/health`,可以避免上游抖動造成誤判。

## 高並發設計

### Redis:從「建議」到「必須」

多副本下,per-key 的 RPM/TPM 計數、router 的共快取若各副本各算各的,限額形同虚設(兩個副本各放一倍流量)。官方 load balancing 文件對多副本的要求就是**加 Redis 共享 rate limit 狀態**;社群實戰的門檻抓法是:**約 1,000 rps 或 10 個副本以上,Redis 從可選變必須**(lo0 的 day-2 总结)。你的 `cache_params` 指向 Redis 后,限额才全局一致。

### 容量與上游分散

- **副本數估算**:尖峰 rps × 平均請求秒數 ÷ 每副本併發處理數。先實測單副本極限(你的環境:單容器 + 2×3090 上游,可先用 hey/locust 壓),再線性複製。
- **上游侧**:每模型多 deployment 分散到多 provider/region;cooldown + fallback 避免單一上游限流引發風暴。
- **觀測**:每副本 `/metrics`(Prometheus)+ Grafana 彙總;告警至少含:readiness 失敗、PG 連線數、Redis 延遲、429/5xx 比例、spend 表成長率。

## 分階段落地路徑(以作者環境為例)

作者環境現況:redhat9 VM 上單container LiteLLM(Docker、DB 模式)+ Postgres(`LiteLLM_ProxyModelTable` 等)+ 自訂 guardrail(ip-key-allowlist,hooks 套件)。這個起點其實很適合演進,因為 **DB 模式的 guardrail 與模型註冊都存 DB,多副本天然共享**,不用重做。

| 階段 | 動作 | 收益 |
|---|---|---|
| Phase 1 | 第二台 VM 跑同映像、同 DB、同 master/salt key 的副本 + nginx L7 LB(readiness 探針)+ 一部 Redis | 消除 SPOF、可滾動升版、限額一致 |
| Phase 2 | PG 加 standby(Patroni 或受管)+ PgBouncer;spend logs 分區或外移 | DB 容錯、連線瓶頸解除 |
| Phase 3(需要再說) | k8s + Helm chart | 現成的 RollingUpdate、HPA、probes、canary 工具鏈 |

升級 SOP 從此固定:**備份 → pre-migration → 滾動替換(readiness 把關)→ canary 觀察 → 完成或回滾**。

## 方法說明

本文架構要點的依据:LiteLLM 官方文件的 Production Best Practices、Upgrade Guide(zero-downtime upgrades and rollback)、Health Checks 與 Load Balancing 頁面(migration 行為、健康探針路徑、多副本 Redis 要求);社群實務参考 lo0 的 LiteLLM day-2 文章(1 worker/pod、串流超時、Redis 門檻約 1k rps/10 副本——屬社群經驗值而非官方 SLA);master key 弱預設 gate(v1.104.0)、salt key 加密行為與輪換程序、DB 模式 guardrail 共享,則為作者環境實測驗證。容量估算公式與分階段路径為作者整理,數字(如 6000 秒超時)来自社群單例,引用時請連同條件。

- LiteLLM 官方文件:https://docs.litellm.ai/docs/proxy/prod 、/upgrade_guide 、/health 、/load_balancing
- 社群 day-2 實務:https://blog.lo0.es/en/posts/litellm-day-2-high-availability/

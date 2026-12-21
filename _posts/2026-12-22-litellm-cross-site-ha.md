---
title: "LiteLLM 跨 Site HA 架構比較：共享資料庫、獨立資料平面、主備與全域配額"
date: 2026-12-22
description: "企業導入 LiteLLM 並要求跨 Site 高可用時，可比較共享 PostgreSQL 主動-主動、每 Site 獨立資料平面＋Global Control Plane、主備熱 standby，以及共享 Redis 全域配額方案。本文比較一致性、故障隔離、RTO/RPO、優缺點與適合場景，並列出官方文件特別提醒的設計限制。"
tags: [litellm, high-availability, multi-region, postgres, redis, global-control-plane, disaster-recovery, enterprise]
---

# LiteLLM 跨 Site HA 架構比較：共享資料庫、獨立資料平面、主備與全域配額

**跨 Site HA** 與單一機房內的 replicas/availability zones 不是同一層問題。單機房 HA 解決「容器、節點或 availability zone 掛了還能服務」；跨 Site HA 還要處理**整個 Site 出包、Site 之間網路延遲、資料一致性、共享依賴與 Disaster Recovery**。

設計前先決定三件事：

1. **流量如何路由**：GSLB、DNS 或 L7 負載平衡器，依 latency、location 或 weighted 政策選 Site。
2. **哪些資料必須強一致**：keys、teams、users、budgets、spend、授權計數，還是可接受各 Site 最終一致。
3. **全域配額是否必要**：若需要企業統一 RPM/TPM，就不能只把各 Site Redis 當成獨立計數器。

## 方案一覽

| 方案 | 資料模型 |一致性 | 故障隔離 | RTO / RPO 特徵 | 適合場景 |
|---|---|---|---|---|---|
| **A. 共享 DB 跨 Site 主動-主動** | 多 Site LiteLLM，共用一個可寫 PostgreSQL primary；各 Site 本地 Redis | 強一致，單一真實來源 | Site 隔離佳；DB primary 仍是共享依賴 | Site 出包可快速切流；DB 出包要 DB failover 或異地 replica | 同雲、近距網路、重視一致性與簡單維運 |
| **B. 每 Site 獨立資料平面＋Global Control Plane** | 各 Site 各自 PG、Redis、keys、budgets、master key；GCP 提供中央管理與報表 | 各 Site 最終一致，不保證全域 budgets 一致 | 最高，一個 Site 出包不影響其他 Site | 本地服務不受其他 Site 影響；跨 Site 資料不同步是主要取捨 | 資料駐留、合規、多雲，且願意接受各 Site 獨立維運 |
| **C. 主備 Active-Passive** | A Site 服務，B Site 熱 standby；共用 DB 並準備異地 replica | 強一致，單一寫者 | 中；備用 Site 平時閒置 | RTO 含偵測、DNS TTL、DB promote、預熱；RPO 受 replication lag 影響 | 主要要 DR，不主要要全天候流量分散 |
| **D. 在 A 上疊加共享 Redis** | 共享 DB，但 rate-limit 計數改由跨 Site 共享 Redis | 強一致，但增加跨區延遲與共享依賴 | 中；Redis 成為新共享依賴 | 全域配額可控，但 Redis 出包要單獨演練 | 必須執行企業全域 RPM/TPM 的場景 |

![跨 Site 共享資料庫主動-主動架構](/assets/images/litellm-cross-site-ha/shared-database.png)

![每 Site 獨立資料平面與 Global Control Plane](/assets/images/litellm-cross-site-ha/independent-gcp.png)

## 方案 A：共享資料庫跨 Site 主動-主動

### 適用結構

- 每個 Site 部署至少兩個 LiteLLM serving replicas。
- 所有 Site 使用**同一個邏輯可寫 PostgreSQL primary**。
- 每個 Site 有本地 Redis，供本地 replicas 使用 rate-limit、router state 與 cache。
- GSLB/DNS/L7 依 latency、location 或 weighted 政策路由。
- 異地 PostgreSQL replica 用於 DR；事先定義 promote 與寫入導向程序。

### 優點

- keys、teams、users、configuration、spend 與授權計數有一個真實來源。
- 管理驗證與金鑰一致性較簡單；開源 proxy 即可採用共享資料庫設計。
- 雙 Site 都能服務流量，Site 出包時只需把路由移除該 Site。
- 升版可逐 Site 滾動，並用 canary 檢查。

### 缺點

- **所有區域閘道都依賴可寫 primary**：DB primary 是跨 Site 共享依賴，不能只靠多 Site マスク它。
- 每次 key 驗證、模型設定、預算與 spend 寫入可能跨 Site 存取資料。
- Authentication caches、configuration reloads、read-replica lag 與 batched spend writes，都可能延遲跨區域更新。
- 各 Site Redis 的限額計數不自動合併；背景工作也可能有不同 ownership locks。
- surviving Site 必須預留足夠容量，否則另一 Site 出包後會過載。

### 適合場景

適合同一雲端或近距網路、重視資料一致性與維運簡單的企業。若業務要求「整個 DB區域出包也不停serve」，還要單獨設計 DB 的異地 failover，不能只把 LiteLLM 做成多副本。

## 方案 B：每 Site 獨立資料平面＋Global Control Plane

### 適用結構

- 每個 Site 是完整獨立部署：LiteLLM、PostgreSQL、Redis、keys、teams、budgets、master key。
- Global Control Plane 提供中央管理與報表。
- 每個 Site 有自己的路由與故障處理程序。

### 優點

- 最強的故障隔離：一個 Site 整個出包，不會拖垮其他 Site。
- 本地延遲低，不依賴跨 Site 的可寫 DB。
- 可符合資料駐留、合規與多雲部署需求。
- 各 Site 可依本地流量與容量獨立擴縮。

### 缺點

- 各 Site 的 keys、budgets、spend 與授權計數不會自動全域一致。
- 全域預算、配額與報表需要額外設計，不能假設資料平面會自動同步。
- Global Control Plane 需要 **Enterprise license**。
- 每個 Site 都要維護完整資料層與金鑰程序，維運成本隨 Site 數成長。
- 如果中央控制面只負責管理與報表，不能假設它會即時修正各 Site 的資料不一致。

### 適合場景

適合有資料駐留或合規要求、多雲部署，且能接受「各 Site 資料最終一致」的企業。若業務要求全域預算嚴格一致，就要另外設計中央記帳、異步聚合或強一致控制機制。

## 方案 C：主備 Active-Passive

### 適用結構

- Region/Site A 持續服務，Site B 維持熱 standby。
- 共用資料庫，並準備異地 read replica。
- standby 預留容量、上游 provider 存取與必要設定。
- 故障時偵測、移除故障路由、必要時 promote DB replica，再切回服務。

### 優點

- 單一寫者，資料一致性模型最簡單。
- 平時不需要兩個 Site 同時承載全量流量，成本較 A 低。
- 適合以 DR 為主要目標的企業。
- 升版與 failover 程序容易標準化。

### 缺點

- RTO 不只是 DNS 切流：還包含偵測、TTL、DB promote、連線恢復與預熱。
- RPO 受 replication lag 影響；非同步 replica 可能有資料損失。
- standby 可能因憑證過期、配額不足或設定缺失而無法馬上接流量。
- 平時閒置容量與定期演練是必要成本。

### 適合場景

適合主要要求「區域災難時能復原」，而不是要求兩個 Site 同時分擔流量的企業。正式上線前必須定期演練 standby，確認憑證、配額、設定與上游存取都有效。

## 方案 D：在共享 DB 架構上疊加共享 Redis

這不是完全獨立的資料拓樸，而是為方案 A 補上**全域限額**的選項。

- 若兩個 Site 各用本地 Redis，官方文件舉例：每 Site 100 RPM，兩 Site 合計可能放行 **200 RPM**。
- Shared PostgreSQL 不會自動把這些計數合併成全域限額。
- 共享 Redis 可以集中計數，但會帶來跨區延遲與新的共享依賴。
- 也可在 GSLB/L7 層執行全域配額，把 LiteLLM 的本地限額當成第二層保護。

**選擇原則**：若全域配額只是軟性目標，可接受每 Site 各自配額並在文件中說明；若必須嚴格執行，才採用共享 Redis 或中央 L7 限額，並為 Redis 出包設計降級行為。

## 官方文件特別提醒的 LiteLLM 設計限制

以下項目不只是一般 HA 最佳實務，而是 LiteLLM 多區域文件明確要求或警告：

1. **共享部署的連線與金鑰**：`DATABASE_URL`、`LITELLM_MASTER_KEY`、`LITELLM_SALT_KEY` 與企業功能所需的 `LITELLM_LICENSE` 需一致；`LITELLM_SALT_KEY` 在升版過程中不要替換。
2. **Migration 只能集中協調**：serving instances 可設 `DISABLE_SCHEMA_UPDATE=true`，由 Helm migration job 或共享部署 pipeline 只跑一次，不要每個區域各自 migration。
3. **統一版本與設定來源**：各區域使用相同 release 與 configuration source，再為各區域設定網路端點與 provider 存取。
4. **本地 Redis 不等於全域限額**：跨 Site 全域配額要另外設計並測試。
5. **背景工作所有權**：各區域 Redis 可能產生獨立 ownership locks；DB-wide cleanup、預算重設與 exports 要協調，failover 時要確認哪個 Site 擁有工作。
6. **DB 不可達時的 readiness**：預設 DB 不可達時 readiness 回 503。`allow_requests_on_db_unavailable` 可讓 readiness 維持 200，但會改變 authentication 與 enforcement；啟用前要先理解 graceful DB unavailability。
7. **健康檢查範圍**：`/health/liveliness` 與 `/health/readiness` 不會發 LLM 請求；若要檢查認證、模型存取與 provider 連線能力，要另外設計受控 synthetic request。
8. **容量預留**： surviving replicas 必須有足夠容量承接其他 Site 的流量，單機房的 PodDisruptionBudget 不能防止 node 或 zone 失效。

## 跨 Site 故障切換 SOP

1. **先定義指標**：寫下 Site 出包與 DB 出包各自的 RTO/RPO，以及是否需要全域配額。
2. **基線檢查**：確認各 Site readiness、synthetic request、DB 連線、Redis、上游 provider 與剩餘容量。
3. **Site 出包**：在 GSLB/DNS/L7 移除故障 Site，將流量導向 surviving Site；不要等待整個 Site 自行恢復再切流。
4. **判斷 DB 是否也出包**：若共享 primary 不可達，不能只切 Site 路由；要執行 DB failover/promote，或明確啟用經審慎評估的 degraded 模式。
5. **保護既有請求**：planned drain 時讓串流完成，確認 spend queues 恢復，避免突然關閉造成請求中斷。
6. **驗證資料與工作所有權**：檢查 keys、budgets、spend、background job ownership 與授權功能是否正常。
7. **Failback**：先確認原 Site 與 DB 都恢復，再逐步把流量切回，避免兩個 Site 同時過載。

## 建議決策

- **同雲/近距、重視一致性與簡單維運**：選 **A**。
- **資料駐留、合規或多雲，且能接受各 Site 獨立資料**：選 **B**。
- **主要要 DR、不主要要主動流量分散**：選 **C**。
- **必須嚴格執行全域 RPM/TPM**：在 A 上評估 **D**，或把全域限額移到 GSLB/L7。

若還沒決定，先用 A 打單機房內的 HA 基礎，再依上述條件補 Site 與 DB 的故障域設計；不要一開始就把「多副本」當成跨 Site HA 的答案。

## 方法說明與來源

本文的拓樸、共享資料庫行為、 regional Redis 限額、背景工作所有權、readiness 與 migration 限制，依 LiteLLM 官方文件整理；Global Control Plane 的中央管理報表與 Enterprise license 需求也依官方文件記載。RTO/RPO 未給固定秒數，因實際時間仍取決於 DNS TTL、DB promotion、預熱、網路與容量。

- Multi-Region Deployment：https://docs.litellm.ai/docs/proxy/multi_region
- High Availability Overview：https://docs.litellm.ai/docs/proxy/deploy/ha/overview
- Production Best Practices：https://docs.litellm.ai/docs/proxy/prod
- Deploy Reference Architectures：https://docs.litellm.ai/docs/proxy/deploy

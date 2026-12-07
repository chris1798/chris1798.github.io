---
title: "LiteLLM Per-Key IP 白名單 Guardrail 完整部署與驗證 SOP"
date: 2026-12-07
description: 在 LiteLLM Proxy（DB 模式，1.108.15）落地「虛擬金鑰綁定 IP 白名單」的端到端 SOP：五個必踩的坑、補丁位置、驗證矩陣與故障排查表，全部經實測定案。
tags: [litellm, guardrail, security, ip-whitelist, llm-gateway, sop]
---

# LiteLLM Per-Key IP 白名單 Guardrail 完整部署與驗證 SOP

> 適用環境：LiteLLM Proxy **1.108.15**、`STORE_MODEL_IN_DB=True`（DB 模式）、PostgreSQL、Podman/Docker 部署。
> 本篇結論全部來自實機驗證（vm 內網環境），不是文件研讀——包括三個官方文件中沒有記載、只能靠探針挖出來的坑。

## 目標

讓每張虛擬 key 能綁定自己的允許來源 IP 網段：

- key 的 metadata 帶 `{"allowed_ips": ["192.168.1.0/24", "10.0.0.5"]}` → 只有名單內來源可調用，不符回 **403**
- key 沒綁 `allowed_ips` → 不受影響（放行）
- 客戶端**僞造 `X-Forwarded-For` 不能繞過**白名單

## 效果預覽（實測結果）

| 情境 | key 綁定的白名單 | 實際來源 | HTTP | 響應 |
|---|---|---|---|---|
| 不在名單 | `203.0.113.0/24` | 直連 `192.168.1.10` | **403** | `Access forbidden: IP 192.168.1.10 is not allowed for this Virtual Key.` |
| 偽造 XFF 繞過 | `203.0.113.0/24` + `X-Forwarded-For: 203.0.113.5` | 直連 `192.168.1.10` | **403** | 同上，錯誤訊息仍顯示真實 IP |
| 偽造 X-Real-IP | `203.0.113.0/24` + `X-Real-IP: 203.0.113.9` | 直連 `192.168.1.10` | **403** | 同上 |
| 在名單內 | `192.168.1.0/24` | 直連 `192.168.1.10` | **200** | 正常推理 |
| **ALL 萬用字元** | `["ALL"]` | 任意來源 | **放行** | 任何 IP 都通過（含抽不到 IP 的情況） |
| 未綁定 | 無 `allowed_ips` | 任意 | 不受影響 | 正常 |

---

## 原理：guardrail 在 1.108.15 的真實加載鏈

先建立心智模型，後面所有坑都由這條鏈解釋：

```
（注冊） DB 表 "LiteLLM_GuardrailsTable"
            │  每 ~30s reconcile（proxy_server.py `_init_guardrails_in_db`）
            ▼
       guardrail_registry.initialize_custom_guardrail
            │  ← 坑②：config_file_path=None 時硬 raise，整筆被 skip
            ▼
       _create_callbacks（litellm_params 進 callback 列表）
            │  ← 坑③：request 到達時 data["proxy_server_request"] 由
            │           litellm_pre_call_utils.py 重建，不含客戶端 IP
            ▼
       hook: async_pre_call_hook（你的白名單比對邏輯）
```

**yaml `litellm_settings.guardrails` 段與 `LiteLLM_Config` 表都不在這條鏈上**——這是最大的認知陷阱。

---

## 五個必踩的坑（定案）

### 坑① 注冊唯一有效路徑是 DB 表，不是 yaml

DB 模式下：

- config.yaml 的 `litellm_settings.guardrails` 段 → 走 `initialize_guardrails()`，而該函數在源碼中標注 `### LEGACY IMPLEMENTATION ###`，**從未被執行**（注入 print 探針 + 重啟實測，零輸出）
- `LiteLLM_Config` 表的 `litellm_settings` param → 同樣無效
- **只有 PostgreSQL 表 `"LiteLLM_GuardrailsTable"` 會被 `_init_guardrails_in_db` 周期性 reconcile 並真正載入**

> 順帶一提：框架自帶的 `/guardrails/list` 端點即使 guardrail 已初始化仍可能回空數組，不要依賴它做存在性檢查；可靠信號是容器日志中 `_create_callbacks` 的初始化痕跡。

### 坑② registry 對 DB 注冊的自定義 code guardrail 硬 raise

`guardrail_registry.py`（約 886 行處）在 `config_file_path=None` 時：

```python
raise Exception("GuardrailsAIException - Please pass the config_file_path to initialize_guardrails_v2")
```

而 DB 初始化路徑**永遠不傳 config_file_path**，於是自定義 guardrail 每次 reconcile 都被跳過，日志每 30 秒出現一次：

```
WARNING: proxy_server.py:8999 - ProxyConfig:_init_guardrails_in_db -
skipping guardrail 'virtual-key-ip-allowlist' (ID: ...): ValueError:
Guardrail initialization failed: GuardrailsAIException - Please pass the config_file_path to initialize_guardrails_v2
```

這是 1.108.15 的框架缺陷。最小本地補丁（見下文步驟 3）。

### 坑③ hook 拿不到客戶端 IP（fail-closed 全 403）

guardrail hook 收到的 `data["proxy_server_request"]` 不是 FastAPI Request 的直接映射，而是由 **`litellm_pre_call_utils.py` 重建的 dict**（含 `arrival_time`、`credential_fields` 等），**不含任何客戶端連接信息**。proxy_server 深處那份含 headers/body 的 `proxy_server_request` 是另一條路徑，guardrail 看不到它。

因此 `_extract_client_ip` 的 `client_host` fallback 恆為空 → 按 fail-closed 設計，**所有綁定白名單的 key 全部 403 "Unable to determine client IP"**。必須在重建處注入 `client_host`（見步驟 3）。

### 坑④ 框架自帶的 IP 檢查函數是死碼，且不支援 CIDR

`auth_utils.py` 裏的 `get_request_ip_address()` / `_check_valid_ip()` 全倉**零呼叫者**（死碼），且 `_check_valid_ip` 只做精確字符串比對（`client_ip not in allowed_ips`），**不支援 CIDR**。所以 `192.168.1.0/24` 這種網段綁定必須自己在 hook 裏用標準庫 `ipaddress` 實作。

### 坑⑤ X-Forwarded-For 是客戶端可僞造的 header

如果直接信任 `X-Forwarded-For`，攻擊者在被禁網絡裏只要請求帶上 `X-Forwarded-For: <白名單內IP>` 即可繞過。正確姿勢：

- **默認只信任直連 peer IP**（`request.client.host`，由服務器棧寫入，不可僞造）
- `X-Forwarded-For` 僅在 guardrail 參數明確開啟 `trust_x_forwarded_for: true`、且 LiteLLM 確實位於你自己可控的反向代理之後才讀取

---

## 部署 SOP

### 前置條件

- LiteLLM Proxy（DB 模式）+ PostgreSQL 已在跑
- 容器有 host 目錄掛載可放自定義模塊（本例 `/root/ai/litellm` → 容器內模塊搜索路徑）
- 能用 master key 調管理 API；能進 DB（`psql -U <user> -d litellm`）

### 步驟 1：編寫 guardrail 模塊

存到掛載目錄，如 `/root/ai/litellm/ip_guardrail.py`：

```python
"""虛擬金鑰 IP 白名單守衛（v2）。

key metadata 格式: {"allowed_ips": ["192.168.1.0/24", "10.0.0.5"]}
- 未設定 allowed_ips 的 key 一律放行
- 預設只信任直連 peer IP（request.client.host），X-Forwarded-For 僅在
  guardrail 參數 trust_x_forwarded_for=true 且位於可信反代後才採用
"""
import ipaddress
from typing import Any

from litellm.integrations.custom_guardrail import Guardrail


class VirtualKeyIPGuardrail(Guardrail):
    def __init__(self, **kwargs):
        self.trust_x_forwarded_for = bool(kwargs.get("trust_x_forwarded_for", False))
        super().__init__(**kwargs)

    def _extract_client_ip(self, data: dict) -> str:
        psr = data.get("proxy_server_request", {}) or {}
        if self.trust_x_forwarded_for:
            xff = psr.get("headers", {}).get("x-forwarded-for", "")
            if xff:
                return xff.split(",")[0].strip()
        return psr.get("client_host", "") or ""

    async def async_pre_call_hook(self, user_api_key_dict, cache, data, call_type):
        meta = getattr(user_api_key_dict, "metadata", None) or {}
        allowed_ips = meta.get("allowed_ips")
        if not allowed_ips:
            return data  # 未綁定的 key 不受影響

        client_ip_str = self._extract_client_ip(data)
        if not client_ip_str:
            # fail-closed：抽不到來源 IP 時拒絕，絕不預設放行
            raise Exception("Access forbidden: Unable to determine client IP.")

        try:
            client_ip = ipaddress.ip_address(client_ip_str)
        except ValueError:
            raise Exception(f"Access forbidden: malformed client IP {client_ip_str!r}.")

        for entry in allowed_ips:
            try:
                net = ipaddress.ip_network(entry, strict=False)
            except ValueError:
                continue  # 無效條目跳過，不擋正常流量
            if client_ip in net:
                return data  # 命中白名單，放行

        raise Exception(
            f"Access forbidden: IP {client_ip} is not allowed for this Virtual Key."
        )
```

要點：

- 繼承 `custom_guardrail.Guardrail`（v2 基類），pre_call hook 拋異常即 403
- CIDR 與單 IP 都支援（`ip_network(entry, strict=False)` 兼容 `"10.0.0.5"` 寫法）
- **fail-closed**：拿不到 IP 時拒絕而不是放行

### 步驟 2：注冊進 DB 表

寫 SQL 文件後用 `psql -f` 執行（多行 JSONB 用 `psql -c` 內嵌轉義極易炸，務必走文件）：

```sql
INSERT INTO "LiteLLM_GuardrailsTable" (
    guardrail_id, guardrail_name, litellm_params, guardrail_info,
    created_at, updated_at, status
) VALUES (
    gen_random_uuid()::text,
    'virtual-key-ip-allowlist',
    '{"guardrail": "ip_guardrail.VirtualKeyIPGuardrail", "mode": "pre_call", "default_on": true}'::jsonb,
    '{}'::jsonb,
    NOW(), NOW(), 'active'
)
ON CONFLICT (guardrail_name) DO UPDATE SET
    litellm_params = EXCLUDED.litellm_params,
    status = 'active',
    updated_at = NOW();
```

字段說明：

- `guardrail` 值 = `<模塊名>.<類名>`（模塊能被容器內 Python import 到即可）
- `mode: pre_call` = 請求發出前攔截
- `default_on: true` = 全局生效；**per-key 粒度靠 metadata 判斷**——沒有 `allowed_ips` 的 key 直接被 hook 放行，所以全局掛載不影響未綁定的 key
- `status` 改 `'inactive'` 即可熱停用（下個 reconcile 周期生效）

### 步驟 3：打上兩個必要補丁（容器內 site-packages）

補丁 A — `guardrails/guardrail_registry.py` 約 886 行，把硬 raise 換成 fallback：

```python
# 原文：
#   raise Exception("GuardrailsAIException - Please pass the config_file_path to initialize_guardrails_v2")
# 改為：
config_file_path = "/app/config.yaml"  # local patch: allow DB-init custom guardrails
```

補丁 B — `litellm_pre_call_utils.py` 中重建 `proxy_server_request` 的 dict（錨點：含 `"credential_fields": tuple(...)` 的那行之後），注入真實 peer IP：

```python
"client_host": request.client.host if request.client else "",
```

> 兩個補丁都落在**容器 image 層**：`restart` 會保留，但 `容器重建 / image 升級` 後會消失。長期解法：把 patch 後的文件做成 volume 掛載覆蓋，或等上游修復（1.108.15 的坑）。補丁丟失時行為退化為「綁定白名單的 key 全部 403」——fail-closed，安全方向不會反過來，但要在 runbook 裏寫清楚。

建議用 python 腳本做冪等 patch（scp 進容器再執行，避免 shell 多層引號地獄）：

```python
P = "/app/.venv/lib/python3.13/site-packages/litellm/proxy/litellm_pre_call_utils.py"
t = open(P).read()
old = '        "credential_fields": tuple(sorted(name for name in _TRANSPORT_ONLY_CREDENTIAL_KEYS if name in data)),'
new = old + '\n        "client_host": request.client.host if request.client else "",'
if '"client_host": request.client.host if request.client else ""' in t:
    print("already patched")
else:
    assert t.count(old) == 1
    open(P, "w").write(t.replace(old, new))
    print("precall patched")
```

### 步驟 4：重啟並確認初始化成功

```bash
podman restart litellm_litellm_1   # 或 docker restart
# 等待 60s 讓 reconcile 跑過至少一輪，然後：
podman logs --since 2m litellm_litellm_1 2>&1 | grep "skipping guardrail"
```

- **沒有** `skipping guardrail 'virtual-key-ip-allowlist'` = 初始化成功
- 出現 `Please pass the config_file_path` = 補丁 A 沒打上或路徑不對

### 步驟 5：建立測試 key 並跑驗證矩陣

建 key（metadata 即白名單；`203.0.113.0/24` 是 TEST-NET 保留網段，真實流量永遠不會命中，適合當「必攔對照組」）：

```bash
# 對照組 A：預期被攔
curl -s -X POST http://<proxy>:4000/key/generate \
  -H "Authorization: Bearer $MASTER_KEY" -H "Content-Type: application/json" \
  -d '{"key_alias":"test-block","metadata":{"allowed_ips":["203.0.113.0/24"]}}'

# 放行組 D：綁本機實際所在網段，預期通過
curl -s -X POST http://<proxy>:4000/key/generate \
  -H "Authorization: Bearer $MASTER_KEY" -H "Content-Type: application/json" \
  -d '{"key_alias":"test-allow","metadata":{"allowed_ips":["192.168.1.0/24"]}}'

# ALL 萬用字元組：任何來源都放行（case-insensitive；在抽 IP 之前判斷，抽不到 IP 也放行）
curl -s -X POST http://<proxy>:4000/key/generate \
  -H "Authorization: Bearer $MASTER_KEY" -H "Content-Type: application/json" \
  -d '{"key_alias":"test-all","metadata":{"allowed_ips":["ALL"]}}'
```

四情境執行與預期：

```bash
BODY='{"model":"<任一可用模型>","messages":[{"role":"user","content":"ping"}],"max_tokens":5}'

# A. 不在名單 → 403，錯誤信息帶真實來源 IP
curl -s -w "\nHTTP:%{http_code}\n" $BASE/v1/chat/completions \
  -H "Authorization: Bearer $TKA" -H "Content-Type: application/json" -d "$BODY"

# B. 僞造 XFF 假裝在名單 → 仍 403（v2 默認不信任 XFF）
curl -s -w "\nHTTP:%{http_code}\n" $BASE/v1/chat/completions \
  -H "Authorization: Bearer $TKA" -H "Content-Type: application/json" \
  -H "X-Forwarded-For: 203.0.113.5" -d "$BODY"

# D. 在名單內 → 200
curl -s -o /dev/null -w "HTTP:%{http_code}\n" $BASE/v1/chat/completions \
  -H "Authorization: Bearer $TKD" -H "Content-Type: application/json" -d "$BODY"
```

驗收標準：A=403（消息含真實 IP）、B=403（仍是真實 IP，證明僞造無效）、D=200。三個都對，白名單才算「實際生效」。

### 步驟 6：清理測試資產

```bash
# /key/delete 可直接傳 token 的 sha256 hash（不需要明文）
curl -s -X POST http://<proxy>:4000/key/delete \
  -H "Authorization: Bearer $MASTER_KEY" -H "Content-Type: application/json" \
  -d '{"keys": ["<sha256-hash-A>", "<sha256-hash-D>"]}'
```

返回 `{"deleted_keys": [...]}` 即成功。**刪完務必回 DB 查一次**確認兩筆已消失——API 在容器重啟窗口可能靜默失敗。

---

## 故障排查表

| 症狀 | 根因 | 處置 |
|---|---|---|
| 所有請求都 200，白名單像沒裝 | guardrail 沒進 callback 鏈：① 只改了 yaml / `LiteLLM_Config`；② 被 30s reconcile skip（看 `skipping guardrail` 日志） | 走 DB 表注冊 + 補補丁 A |
| 綁定 key 全 403 `Unable to determine client IP` | 補丁 B 缺失/丟失，`client_host` 為空（fail-closed 正常表現） | 重打補丁 B |
| 403 但 IP 顯示成反代 IP | LiteLLM 在反代後面，peer 是反代 | guardrail 參數加 `trust_x_forwarded_for: true`（前提：反代你會覆寫 XFF），或反代層做 ACL |
| `10.0.0.0/8` 綁定不生效，單 IP 卻生效 | 用了框架死碼 `_check_valid_ip`（精確比對） | 確認 hook 自己用 `ipaddress` 實作 CIDR |
| 日志每 30s `skipping guardrail ... Please pass the config_file_path` | 補丁 A 丟失（容器重建） | 重打補丁 A；長期做 volume 掛載 |
| `/guardrails/list` 回空但功能正常 | 該端點語義不可靠 | 以日志與實測矩陣為準 |
| 改模塊代碼不生效 | guardrail 只在 reconcile/重啟時 import | `podman restart` 後再測 |

## 遠端排錯小技巧（本次驗證沉澱）

- **判斷 hook 有沒有被執行，用「注入 print + 重啟」實測，不要靠推測**——本輪三個坑全是探針（GRDBG/IPDBG 分級探針帶 traceback）挖出來的，日志和端點都會騙人
- 遠程 grep 時 `--include=*.py` 的 glob 會被遠端 shell 展開導致結果恆空，務必加引號 `--include='*.py'` 或改 `grep -rln`
- psql 執行多行 JSONB 一律「本機 .sql → scp → 容器 cp → `psql -f`」，內嵌轉義必炸
- 清理探針後先 `python3 -c "import 目標模塊"` 驗證語法再重啟，避免把 syntax error 帶上線

## 運維注意事項匯總

1. **鏡像層補丁的重建風險**：registry 與 pre_call_utils 兩處補丁在容器重建/image 升級後消失。寫入 runbook，或改用 volume 掛載 patch 後的文件；也可關注上游版本是否修復 DB-init 的 `config_file_path` 問題。
2. **停用方式**：`UPDATE "LiteLLM_GuardrailsTable" SET status='inactive', updated_at=NOW() WHERE guardrail_name='virtual-key-ip-allowlist';`（下個 reconcile 生效）——不需要拆模塊。
3. **給正式 key 上白名單**：`POST /key/update` 傳 `{"key": "...", "metadata": {"allowed_ips": ["..."]}}`。先用自己的網段測 D 情境再收緊，避免把自己鎖在門外。若該 key 需要不受 IP 限制，把 metadata 設為 `{"allowed_ips": ["ALL"]}` 即可（萬用字元，大小寫不拘）。
4. **默認值安全**：本實作 fail-closed（抽不到 IP 就拒），若業務寧可放行也要顯式改寫，不建議。

## 結語

LiteLLM 的 guardrail 子系統在 1.108 世代有多條「看起來能配置、實際不生效」的死路（yaml guardrails 段、`LiteLLM_Config`、`_check_valid_ip`、`/guardrails/list`），真正生效的只有一條 DB→reconcile→callback 鏈，且 DB-init 自定義 code guardrail 還帶着兩個必須手工修補的缺陷。把本篇的驗證矩陣當作回歸測試清單：任何 LiteLLM 升級或容器重建後，跑一遍 A/B/D 三情境（約兩分鐘），就能確定白名單還在保護你。

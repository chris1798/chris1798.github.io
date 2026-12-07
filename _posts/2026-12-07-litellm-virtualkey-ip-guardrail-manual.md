---
title: "LiteLLM VirtualKey 來源 IP 限制機制 —— 完整安裝設定手冊"
date: 2026-12-07
description: 把 per-key IP 白名單 guardrail（含 ALL 萬用字元、防 XFF 偽造）移植到其它 Docker 機器：完整程式檔、DB 註冊 SQL、compose 變更、一鍵打包分發、1.108.0 錨點適配與故障排查，全部經實測定案。
tags: [litellm, guardrail, security, ip-whitelist, docker, installation-manual]
---

# LiteLLM VirtualKey 來源 IP 限制機制 —— 完整安裝設定手冊

> **驗證環境**：LiteLLM Proxy 1.108.15（DB 模式，`STORE_MODEL_IN_DB=True`）＋ PostgreSQL 16 ＋ Podman 5.8（Docker 適用，指令替換見附註）。
> **目標機 1.108.0 適用性**：本套機制已在 1.108.15 實測定案；1.108.0 屬同世代，補丁錨點大概率相同，但**安裝前必跑步驟 0**——若錨點不符，照步驟 2 的候補錨點指引調整。
> 本手冊所有程式碼與設定均自 production 機器（192.168.1.20）原樣取出，含 2026-12-07 上線的 `ALL` 萬用字元版本。
> **其他 LiteLLM 版本未驗證**——補丁錨點行號可能不同，安裝前請先執行「步驟 0：版本檢查」。

---

## 機制概述

- 每張虛擬金鑰（Virtual Key）可在 metadata 綁定 `allowed_ips`，限制只有名單內的來源 IP 能調用
- 支援 CIDR 網段、單一 IP、`"ALL"` 萬用字元（放行任何來源）
- 未綁 `allowed_ips` 的 key 不受影響
- 只信任**直連 peer IP**；`X-Forwarded-For` 等 header 預設忽略（防偽造），僅在 guardrail 參數明確開啟 `trust_x_forwarded_for` 時才讀取
- fail-closed：抽不到來源 IP 時拒絕（403），不會默認放行

---

## 檔案清單

| 檔案 | 用途 | 放置位置 |
|---|---|---|
| `ip_guardrail.py` | guardrail 本體（完整代碼見步驟 1） | `<compose目錄>/ip_guardrail.py` |
| `register_guardrail.sql` | DB 註冊 SQL（見步驟 3） | 執行一次即可 |
| `patches/guardrail_registry.py` | 補丁後的框架檔（見步驟 2） | `<compose目錄>/patches/` |
| `patches/litellm_pre_call_utils.py` | 補丁後的框架檔（見步驟 2） | `<compose目錄>/patches/` |
| `docker-compose.yml` 兩行新增 | volume 掛載（見步驟 4） | 既有 compose 內 |

---

## 步驟 0：版本檢查（其他機器必做）

```bash
# 確認 LiteLLM 版本
docker exec <litellm容器> /app/.venv/bin/python3 -c "import litellm; print(litellm.__version__)"

# 確認兩個補丁錨點存在（各應回傳 1）
docker exec <litellm容器> grep -c "Please pass the config_file_path to initialize_guardrails_v2" \
  /app/.venv/lib/python3.13/site-packages/litellm/proxy/guardrails/guardrail_registry.py
docker exec <litellm容器> grep -c "credential_fields" \
  /app/.venv/lib/python3.13/site-packages/litellm/proxy/litellm_pre_call_utils.py
```

- 兩個錨點都在 → 按本手冊安裝
- 補丁 B 的 `credential_fields` 錨點不在（1.108.0 可能沒有這個較新欄位）→ 改用候補錨點：`repatch.py`（附錄一）會自動依序嘗試三個錨點；全部不符時照腳本錯誤訊息的 grep 指引手動定位
- 其他錨點都不在（版本差異大）→ 找到對應字串後調整補丁位置，或考慮升級到 1.108.15

## 步驟 1：放置 guardrail 模組

將下方完整代碼存為 `<compose目錄>/ip_guardrail.py`：

```python
import ipaddress
from typing import Literal, Optional, Union
from fastapi import HTTPException
from litellm.integrations.custom_guardrail import CustomGuardrail
from litellm.proxy.proxy_server import DualCache, UserAPIKeyAuth


class VirtualKeyIPGuardrail(CustomGuardrail):
    """Per-virtual-key IP allowlist. Key metadata: {"allowed_ips": ["10.0.0.0/8", ...]}
    Special value: {"allowed_ips": ["ALL"]} -> allow any source IP (wildcard, case-insensitive).
    Direct-connect peer IP is authoritative; forwarded headers are only trusted
    when trust_x_forwarded_for=True (set in guardrail litellm_params behind a
    trusted reverse proxy), otherwise clients could forge X-Forwarded-For."""

    def __init__(self, guardrail_name: str = "virtual-key-ip-allowlist", **kwargs):
        kwargs.setdefault("default_on", True)
        super().__init__(guardrail_name=guardrail_name, **kwargs)
        self.trust_x_forwarded_for = bool(kwargs.get("trust_x_forwarded_for", False))

    def _extract_client_ip(self, data: dict) -> str:
        psr = data.get("proxy_server_request", None) or {}
        if self.trust_x_forwarded_for:
            headers = psr.get("headers", {}) or {}
            if cf_ip := headers.get("cf-connecting-ip"):
                return cf_ip.strip()
            if xff := headers.get("x-forwarded-for"):
                return xff.split(",")[0].strip()
            if real_ip := headers.get("x-real-ip"):
                return real_ip.strip()
        return psr.get("client_host", "") or ""

    async def async_pre_call_hook(
        self,
        user_api_key_dict: UserAPIKeyAuth,
        cache: DualCache,
        data: dict,
        call_type: Literal[
            "completion",
            "text_completion",
            "embeddings",
            "image_generation",
            "moderation",
            "audio_transcription",
        ],
    ) -> Optional[Union[Exception, str, dict]]:
        metadata = user_api_key_dict.metadata or {}
        allowed_ips = metadata.get("allowed_ips")

        # Key without allowed_ips -> allow (set fail-closed here to force allowlist globally)
        if not allowed_ips:
            return data

        # Wildcard: allowed_ips containing "ALL" (case-insensitive) -> allow any source IP,
        # even when the client IP cannot be determined.
        if any(str(entry).strip().upper() == "ALL" for entry in allowed_ips):
            return data

        client_ip_str = self._extract_client_ip(data)
        if not client_ip_str:
            raise HTTPException(status_code=403, detail="Access forbidden: Unable to determine client IP.")

        try:
            client_ip = ipaddress.ip_address(client_ip_str)
            is_allowed = any(
                client_ip in ipaddress.ip_network(cidr, strict=False)
                for cidr in allowed_ips
            )
        except ValueError:
            is_allowed = False

        if not is_allowed:
            raise HTTPException(
                status_code=403,
                detail=f"Access forbidden: IP {client_ip_str} is not allowed for this Virtual Key.",
            )

        return data


ip_guardrail_instance = VirtualKeyIPGuardrail()
```

要點：
- 繼承 `CustomGuardrail`（v2 基類），pre_call hook 拋 HTTPException 403 即攔截
- CIDR 與單 IP 都支援（`ip_network(entry, strict=False)`）
- `["ALL"]` 萬用字元在抽 IP 之前判斷（case-insensitive）
- 未綁 `allowed_ips` 的 key 直接放行

## 步驟 2：準備補丁檔（兩選一）

### 方案 A（推薦）：volume 掛載補丁檔

從已部署機器抽出兩個補丁後的框架檔：

```bash
# 在來源機器（已部署且補丁生效的容器）執行：
mkdir -p /root/ai/litellm/patches
podman cp litellm_litellm_1:/app/.venv/lib/python3.13/site-packages/litellm/proxy/guardrails/guardrail_registry.py /root/ai/litellm/patches/guardrail_registry.py
podman cp litellm_litellm_1:/app/.venv/lib/python3.13/site-packages/litellm/proxy/litellm_pre_call_utils.py /root/ai/litellm/patches/litellm_pre_call_utils.py
# 驗證補丁標記（各應為 1）
grep -c "local patch: allow DB-init" /root/ai/litellm/patches/guardrail_registry.py
grep -c "client_host.: request.client.host" /root/ai/litellm/patches/litellm_pre_call_utils.py
```

補丁內容（若需手動重建，兩處改動如下）：

**補丁 A** — `guardrail_registry.py`（1.108.15 約 884 行，`initialize_custom_guardrail` 內）：

```python
        if not config_file_path:
            config_file_path = "/app/config.yaml"  # local patch: allow DB-init custom guardrails
```

（原碼此處是 `raise Exception("GuardrailsAIException - Please pass the config_file_path to initialize_guardrails_v2")`）

**補丁 B** — `litellm_pre_call_utils.py`（1.108.15 約 2307 行，重建 `proxy_server_request` dict 處）：在 `"credential_fields"` 行之後加一行：

```python
        "client_host": request.client.host if request.client else "",
```

### 方案 B（備選）：容器內即時補丁（不動 compose）

適合無法改 compose 的環境。把補丁寫進執行中的容器（**容器重建即失**，需搭配開機重打機制）：

```bash
podman cp repatch.py <容器>:/tmp/repatch.py
podman exec <容器> /app/.venv/bin/python3 /tmp/repatch.py
podman restart <容器>
```

`repatch.py` 為多錨點容錯的冪等腳本（完整代碼見附錄一）：補丁 A 用唯一 raise 行錨點；補丁 B 依序嘗試三個候補錨點（`credential_fields` → `safe_get_request_headers` → `body: copy(data)`），全部不符時退出並給出 grep 定位指引。來源機器 `/root/ai/litellm/repatch.py` 已有同款。

## 步驟 3：DB 註冊 guardrail

> **前提**：目標機器必須是 DB 模式（`STORE_MODEL_IN_DB=True`）。yaml 模式的 `litellm_settings.guardrails` 段**無效**（1.108.x 走 LEGACY 路徑從未被呼叫），這是本機制最大的坑。

將以下 SQL 存為 `register_guardrail.sql`，用 `psql -f` 執行（多行 JSONB 切勿用 `psql -c` 內嵌）：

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
- `guardrail` = `<模塊名>.<類名>`（模塊能被容器內 Python import 到即可，步驟 1/4 已保證）
- `mode: pre_call` = 請求發出前攔截
- `default_on: true` = 全局掛載；per-key 粒度靠 metadata——沒有 `allowed_ips` 的 key 被 hook 直接放行，所以全局掛載不影響未綁定的 key
- 停用：`UPDATE "LiteLLM_GuardrailsTable" SET status='inactive', updated_at=NOW() WHERE guardrail_name='virtual-key-ip-allowlist';`（下個 reconcile 周期生效，不用拆模塊）

## 步驟 4：docker-compose.yml 變更

在 litellm service 的 `volumes:` 段新增三行（前兩行是模塊掛載，第三行起是補丁掛載）：

```yaml
  litellm:
    # ... 既有設定不動 ...
    volumes:
      - ./config.yaml:/app/config.yaml:z          # 既有（若無則加）
      - ./ip_guardrail.py:/app/ip_guardrail.py:z  # 新增：guardrail 模塊
      - ./patches/guardrail_registry.py:/app/.venv/lib/python3.13/site-packages/litellm/proxy/guardrails/guardrail_registry.py:z
      - ./patches/litellm_pre_call_utils.py:/app/.venv/lib/python3.13/site-packages/litellm/proxy/litellm_pre_call_utils.py:z
```

注意：
- 容器內 Python 路徑版本（`python3.13`）要與目標鏡像一致，不一致時先 `docker exec <容器> ls /app/.venv/lib/` 確認
- `:z` 後綴是 SELinux 重標籤（RHEL 必須；Ubuntu 可去掉）
- **compose 變更後必須 recreate**：`docker compose up -d`（只重建變化的 service）

## 步驟 4.5：一鍵打包與分發（來源機 → 目標機）

來源機器（192.168.1.20）已備好 bundle（含 5 個檔案：`ip_guardrail.py`、`repatch.py`、`register_guardrail.sql`、`patches/guardrail_registry.py`、`patches/litellm_pre_call_utils.py`）：

```bash
# 來源機器：重新打包（檔案有更新時）
cd /root/ai/litellm
sudo tar czf /tmp/vkey-ip-guardrail-bundle.tar.gz \
  ip_guardrail.py repatch.py register_guardrail.sql \
  patches/guardrail_registry.py patches/litellm_pre_call_utils.py
sudo md5sum /tmp/vkey-ip-guardrail-bundle.tar.gz   # 記下 md5 供目標機核對

# 傳輸（依環境選一）
scp /tmp/vkey-ip-guardrail-bundle.tar.gz user@<目標機>:/tmp/

# 目標機：核對 md5 後解壓到 compose 目錄（檔案會落在正確位置）
md5sum /tmp/vkey-ip-guardrail-bundle.tar.gz        # 與來源機比對
mkdir -p <compose目錄> && tar xzf /tmp/vkey-ip-guardrail-bundle.tar.gz -C <compose目錄>
ls <compose目錄>/patches/                          # 應見兩檔
```

解壓後直接接續步驟 3（SQL）與步驟 4（compose）。若目標機無法直連來源機，走 USB/內部檔案傳輸均可，bundle 是自含的。

## 步驟 5：啟動與驗證

```bash
cd <compose目錄>
docker compose up -d          # Podman: sudo bash 執行 podman-compose up -d（必須 root，rootless 會靜默失敗）

# 1. 補丁生效確認（Mounts 含 patches ×2、容器內 grep 標記 ×2）
docker inspect <litellm容器> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{println}}{{end}}' | grep -c patches
docker exec <litellm容器> grep -c "local patch: allow DB-init" /app/.venv/lib/python3.13/site-packages/litellm/proxy/guardrails/guardrail_registry.py

# 2. 初始化無錯誤（等 60s 讓 reconcile 跑過，應為 0）
docker logs --since 2m <litellm容器> 2>&1 | grep -c "Please pass the config_file_path"
```

---

## 使用方式

### 建立綁定白名單的 key

```bash
# CIDR 網段 + 單一 IP 混合
curl -s -X POST http://<proxy>:4000/key/generate \
  -H "Authorization: Bearer $MASTER_KEY" -H "Content-Type: application/json" \
  -d '{"key_alias":"office-only","metadata":{"allowed_ips":["192.168.1.0/24","10.0.0.5"]}}'

# ALL 萬用字元（任何來源放行；case-insensitive）
curl -s -X POST http://<proxy>:4000/key/generate \
  -H "Authorization: Bearer $MASTER_KEY" -H "Content-Type: application/json" \
  -d '{"key_alias":"no-restriction","metadata":{"allowed_ips":["ALL"]}}'
```

### 更新既有 key

```bash
curl -s -X POST http://<proxy>:4000/key/update \
  -H "Authorization: Bearer $MASTER_KEY" -H "Content-Type: application/json" \
  -d '{"key":"***","metadata":{"allowed_ips":["192.168.1.0/24"]}}'
```

### 刪除

```bash
curl -s -X POST http://<proxy>:4000/key/delete \
  -H "Authorization: Bearer $MASTER_KEY" -H "Content-Type: application/json" \
  -d '{"keys":["<token-sha256-hash>"]}'   # 可傳明文 key 或 hash
```

---

## 驗證矩陣（安裝後必跑）

建兩張臨時 key：一張綁 TEST-NET（`203.0.113.0/24`，真實流量永不命中→必攔對照組）、一張綁本機實際網段（應放行）：

| # | 測試 | 預期 |
|---|---|---|
| 1 | TEST-NET key 直連調用 | **403** `Access forbidden: IP <真實IP> is not allowed for this Virtual Key.` |
| 2 | TEST-NET key + 僞造 `X-Forwarded-For: 203.0.113.5` | **仍 403**，錯誤信息顯示真實 IP（header 騙不動） |
| 3 | 本機網段 key 直連 | **200** 正常 |
| 4 | 未綁定 key（如 master key） | 不受影響（正常調用或模型層錯誤，非 403 permission_error） |
| 5 | `["ALL"]` key | 放行（任何來源） |

驗證完刪除臨時 key（DB 查證 `DELETE` 計數）。

---

## 故障排查表

| 症狀 | 根因 | 處置 |
|---|---|---|
| 所有請求都通過，白名單像沒裝 | guardrail 沒進 callback 鏈：yaml 注冊無效（LEGACY）或被 skip | 確認 DB 表有列；看日志 `skipping guardrail` |
| 綁定 key 全 403 `Unable to determine client IP` | 補丁 B 缺失（client_host 沒注入） | 重打補丁 B / 檢查 mount |
| 日志每 30s `skipping guardrail ... Please pass the config_file_path` | 補丁 A 缺失 | 重打補丁 A / 檢查 mount |
| 403 但 IP 是反代 IP | LiteLLM 在反代後面，peer 是反代 | guardrail litellm_params 加 `trust_x_forwarded_for: true`（前提：反代你會覆寫 XFF） |
| CIDR 綁定不生效但單 IP 生效 | 用了框架死碼 `_check_valid_ip`（精確比對） | 確認 hook 自己用 `ipaddress` 實作（本手冊代碼已含） |
| 改模塊代碼不生效 | guardrail 只在 reconcile/重啓時 import | `docker restart` 後再測 |
| `/guardrails/list` 回空但功能正常 | 該端點語義不可靠 | 以日志與驗證矩陣為準 |

---

## 注意事項

1. **版本綁定**：補丁錨點基於 1.108.15。升級 LiteLLM 後先跑步驟 0 檢查，錨點漂移就重新定位。
2. **Volume 掛載方案的重建韌性**：補丁檔在 host 目錄，容器重建自動帶着；但**升級鏡像**後框架檔內容變了，舊補丁檔覆蓋新框架可能衝突——升級前先把 patches/ 裏兩檔更新為新鏡像的對應文件再重打補丁。
3. **XFF 信任開關**：`trust_x_forwarded_for` 在 DB 注冊 SQL 的 `litellm_params` 裏加 `"trust_x_forwarded_for": true`。只在 LiteLLM 位於你自己可控的反代之後時開啓。
4. **fail-closed 設計**：抽不到 IP 就拒絕。若業務寧可放行，需顯式改 hook 邏輯（不建議）。
5. **Docker vs Podman**：指令差異主要是 `docker compose` vs `podman-compose`（後者必須 root 執行）；SELinux `:z` 後綴 RHEL 必須、Ubuntu 可省。
6. **停用/移除**：停用改 DB `status='inactive'`；徹底移除＝刪 DB 列 + compose 三行掛載 + ip_guardrail.py。
7. **與其它 guardrail 相互獨立**：本機制只讀 key metadata 的 `allowed_ips`，不影響同機其它 guardrail（如 laya 內容過濾、GLiNER PII）；其它 guardrail 的掛載檔（`laya_guardrail.py` 等）**不在**本 bundle 內，不需要也不要一併複製。

---

## 附：來源機器實際配置（192.168.1.20，2026-12-07 狀態）

- guardrail DB 列：`virtual-key-ip-allowlist`，`litellm_params={"guardrail":"ip_guardrail.VirtualKeyIPGuardrail","mode":"pre_call","default_on":true}`，status=active
- compose volumes：`./config.yaml`、`./laya_guardrail.py`、`./ip_guardrail.py`、`./patches/guardrail_registry.py`、`./patches/litellm_pre_call_utils.py`
- 實測通過：TEST-NET 403 / 僞造 XFF 403 / 本機網段 200 / ALL 放行


---

## 附錄一：`repatch.py` 完整腳本（方案 B 用；方案 A 不需要）

```python
"""Idempotent re-patch for litellm custom-guardrail DB-init (multi-anchor, 1.108.x).

Patch A: guardrail_registry.py — DB-init custom guardrail raises because
config_file_path is None; fall back to /app/config.yaml.
Patch B: litellm_pre_call_utils.py — inject client_host (peer IP) into the
rebuilt proxy_server_request dict so guardrails can see the caller IP.
Tries anchor candidates in order; exits with guidance if none match.

Usage (inside container): /app/.venv/bin/python3 repatch.py
Then: podman/docker restart <container>. Verify per the install manual's matrix.
"""
import py_compile
import sys

SITE = "/app/.venv/lib/python3.13/site-packages/litellm/proxy"
REG = SITE + "/guardrails/guardrail_registry.py"
PRE = SITE + "/litellm_pre_call_utils.py"

# ---- Patch A: registry config_file_path fallback ----
RAISE_LINE = 'raise Exception("GuardrailsAIException - Please pass the config_file_path to initialize_guardrails_v2")'
FALLBACK = 'config_file_path = "/app/config.yaml"  # local patch: allow DB-init custom guardrails'
t = open(REG).read()
if FALLBACK in t:
    print("patch A: already applied")
else:
    assert t.count(RAISE_LINE) == 1, "patch A anchor count != 1: %d" % t.count(RAISE_LINE)
    open(REG, "w").write(t.replace(RAISE_LINE, FALLBACK))
    print("patch A: applied")

# ---- Patch B: client_host injection ----
INJECT_LINE = '        "client_host": request.client.host if request.client else "",'
t = open(PRE).read()
if INJECT_LINE in t:
    print("patch B: already applied")
else:
    anchors = [
        '        "credential_fields": tuple(sorted(name for name in _TRANSPORT_ONLY_CREDENTIAL_KEYS if name in data)),',
        '        "headers": safe_get_request_headers(request).copy(),',
        '        "body": copy(data),',
    ]
    hit = None
    for a in anchors:
        if t.count(a) == 1:
            hit = a
            break
    if hit is None:
        sys.exit("patch B: no unique anchor found. Locate the rebuilt proxy_server_request dict manually:\n"
                 "  grep -n 'proxy_server_request' " + PRE + "\n"
                 "and add the client_host line inside that dict, then re-run.")
    open(PRE, "w").write(t.replace(hit, hit + "\n" + INJECT_LINE))
    print("patch B: applied after anchor:", hit.strip()[:70])

py_compile.compile(REG, doraise=True)
py_compile.compile(PRE, doraise=True)
print("syntax OK")
```

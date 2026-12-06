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

讓每张虚拟 key 能绑定自己的允许来源 IP 网段：

- key 的 metadata 带 `{"allowed_ips": ["192.168.1.0/24", "10.0.0.5"]}` → 只有名单内来源可调用，不符回 **403**
- key 没绑 `allowed_ips` → 不受影响（放行）
- 客户端**伪造 `X-Forwarded-For` 不能绕过**白名单

## 效果预览（实测结果）

| 情境 | key 绑定的白名单 | 实际来源 | HTTP | 响应 |
|---|---|---|---|---|
| 不在名单 | `203.0.113.0/24` | 直连 `192.168.1.10` | **403** | `Access forbidden: IP 192.168.1.10 is not allowed for this Virtual Key.` |
| 伪造 XFF 绕过 | `203.0.113.0/24` + `X-Forwarded-For: 203.0.113.5` | 直连 `192.168.1.10` | **403** | 同上，错误信息仍显示真实 IP |
| 伪造 X-Real-IP | `203.0.113.0/24` + `X-Real-IP: 203.0.113.9` | 直连 `192.168.1.10` | **403** | 同上 |
| 在名单内 | `192.168.1.0/24` | 直连 `192.168.1.10` | **200** | 正常推理 |
| 未绑定 | 无 `allowed_ips` | 任意 | 不受影响 | 正常 |

---

## 原理：guardrail 在 1.108.15 的真实加载链

先建立心智模型，后面所有坑都由这条链解释：

```
（注册） DB 表 "LiteLLM_GuardrailsTable"
            │  每 ~30s reconcile（proxy_server.py `_init_guardrails_in_db`）
            ▼
       guardrail_registry.initialize_custom_guardrail
            │  ← 坑②：config_file_path=None 时硬 raise，整笔被 skip
            ▼
       _create_callbacks（litellm_params 进 callback 列表）
            │  ← 坑③：request 到达时 data["proxy_server_request"] 由
            │           litellm_pre_call_utils.py 重建，不含客户端 IP
            ▼
       hook: async_pre_call_hook（你的白名单比对逻辑）
```

**yaml `litellm_settings.guardrails` 段与 `LiteLLM_Config` 表都不在这条链上**——这是最大的认知陷阱。

---

## 五个必踩的坑（定案）

### 坑① 注册唯一有效路径是 DB 表，不是 yaml

DB 模式下：

- config.yaml 的 `litellm_settings.guardrails` 段 → 走 `initialize_guardrails()`，而该函数在源码中标注 `### LEGACY IMPLEMENTATION ###`，**从未被执行**（注入 print 探针 + 重启实测，零输出）
- `LiteLLM_Config` 表的 `litellm_settings` param → 同样无效
- **只有 PostgreSQL 表 `"LiteLLM_GuardrailsTable"` 会被 `_init_guardrails_in_db` 周期性 reconcile 并真正载入**

> 顺带一提：框架自带的 `/guardrails/list` 端点即使 guardrail 已初始化仍可能回空数组，不要依赖它做存在性检查；可靠信号是容器日志中 `_create_callbacks` 的初始化痕迹。

### 坑② registry 对 DB 注册的自定义 code guardrail 硬 raise

`guardrail_registry.py`（约 886 行处）在 `config_file_path=None` 时：

```python
raise Exception("GuardrailsAIException - Please pass the config_file_path to initialize_guardrails_v2")
```

而 DB 初始化路径**永远不传 config_file_path**，于是自定义 guardrail 每次 reconcile 都被跳过，日志每 30 秒出现一次：

```
WARNING: proxy_server.py:8999 - ProxyConfig:_init_guardrails_in_db -
skipping guardrail 'virtual-key-ip-allowlist' (ID: ...): ValueError:
Guardrail initialization failed: GuardrailsAIException - Please pass the config_file_path to initialize_guardrails_v2
```

这是 1.108.15 的框架缺陷。最小本地补丁（见下文步骤 3）。

### 坑③ hook 拿不到客户端 IP（fail-closed 全 403）

guardrail hook 收到的 `data["proxy_server_request"]` 不是 FastAPI Request 的直接映射，而是由 **`litellm_pre_call_utils.py` 重建的 dict**（含 `arrival_time`、`credential_fields` 等），**不含任何客户端连接信息**。proxy_server 深处那份含 headers/body 的 `proxy_server_request` 是另一条路径，guardrail 看不到它。

因此 `_extract_client_ip` 的 `client_host` fallback 恒为空 → 按 fail-closed 设计，**所有绑定白名单的 key 全部 403 "Unable to determine client IP"**。必须在重建处注入 `client_host`（见步骤 3）。

### 坑④ 框架自带的 IP 检查函数是死码，且不支援 CIDR

`auth_utils.py` 里的 `get_request_ip_address()` / `_check_valid_ip()` 全仓**零呼叫者**（死码），且 `_check_valid_ip` 只做精确字符串比对（`client_ip not in allowed_ips`），**不支援 CIDR**。所以 `192.168.1.0/24` 这种网段绑定必须自己在 hook 里用标准库 `ipaddress` 实作。

### 坑⑤ X-Forwarded-For 是客户端可伪造的 header

如果直接信任 `X-Forwarded-For`，攻击者在被禁网络里只要请求带上 `X-Forwarded-For: <白名单内IP>` 即可绕过。正确姿势：

- **默认只信任直连 peer IP**（`request.client.host`，由服务器栈写入，不可伪造）
- `X-Forwarded-For` 仅在 guardrail 参数明确开启 `trust_x_forwarded_for: true`、且 LiteLLM 确实位于你自己可控的反向代理之后才读取

---

## 部署 SOP

### 前置条件

- LiteLLM Proxy（DB 模式）+ PostgreSQL 已在跑
- 容器有 host 目录挂载可放自定义模块（本例 `/root/ai/litellm` → 容器内模块搜索路径）
- 能用 master key 调管理 API；能进 DB（`psql -U <user> -d litellm`）

### 步骤 1：编写 guardrail 模块

存到挂载目录，如 `/root/ai/litellm/ip_guardrail.py`：

```python
"""虚拟金鑰 IP 白名單守衛（v2）。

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

要点：

- 继承 `custom_guardrail.Guardrail`（v2 基类），pre_call hook 抛异常即 403
- CIDR 与单 IP 都支援（`ip_network(entry, strict=False)` 兼容 `"10.0.0.5"` 写法）
- **fail-closed**：拿不到 IP 时拒绝而不是放行

### 步骤 2：注册进 DB 表

写 SQL 文件后用 `psql -f` 执行（多行 JSONB 用 `psql -c` 内嵌转义极易炸，务必走文件）：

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

字段说明：

- `guardrail` 值 = `<模块名>.<类名>`（模块能被容器内 Python import 到即可）
- `mode: pre_call` = 请求发出前拦截
- `default_on: true` = 全局生效；**per-key 粒度靠 metadata 判断**——没有 `allowed_ips` 的 key 直接被 hook 放行，所以全局挂载不影响未绑定的 key
- `status` 改 `'inactive'` 即可热停用（下个 reconcile 周期生效）

### 步骤 3：打上两个必要补丁（容器内 site-packages）

补丁 A — `guardrails/guardrail_registry.py` 约 886 行，把硬 raise 换成 fallback：

```python
# 原文：
#   raise Exception("GuardrailsAIException - Please pass the config_file_path to initialize_guardrails_v2")
# 改为：
config_file_path = "/app/config.yaml"  # local patch: allow DB-init custom guardrails
```

补丁 B — `litellm_pre_call_utils.py` 中重建 `proxy_server_request` 的 dict（锚点：含 `"credential_fields": tuple(...)` 的那行之后），注入真实 peer IP：

```python
"client_host": request.client.host if request.client else "",
```

> 两个补丁都落在**容器 image 层**：`restart` 会保留，但 `容器重建 / image 升级` 后会消失。长期解法：把 patch 后的文件做成 volume 挂載覆盖，或等上游修复（1.108.15 的坑）。补丁丢失时行为退化为「绑定白名单的 key 全部 403」——fail-closed，安全方向不会反过来，但要在 runbook 里写清楚。

建议用 python 脚本做幂等 patch（scp 进容器再执行，避免 shell 多层引号地狱）：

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

### 步骤 4：重启并确认初始化成功

```bash
podman restart litellm_litellm_1   # 或 docker restart
# 等待 60s 让 reconcile 跑过至少一轮，然后：
podman logs --since 2m litellm_litellm_1 2>&1 | grep "skipping guardrail"
```

- **没有** `skipping guardrail 'virtual-key-ip-allowlist'` = 初始化成功
- 出现 `Please pass the config_file_path` = 补丁 A 没打上或路径不对

### 步骤 5：建立测试 key 并跑验证矩阵

建 key（metadata 即白名单；`203.0.113.0/24` 是 TEST-NET 保留网段，真实流量永远不会命中，适合当「必拦对照组」）：

```bash
# 对照组 A：预期被拦
curl -s -X POST http://<proxy>:4000/key/generate \
  -H "Authorization: Bearer $MASTER_KEY" -H "Content-Type: application/json" \
  -d '{"key_alias":"test-block","metadata":{"allowed_ips":["203.0.113.0/24"]}}'

# 放行组 D：绑本机实际所在网段，预期通过
curl -s -X POST http://<proxy>:4000/key/generate \
  -H "Authorization: Bearer $MASTER_KEY" -H "Content-Type: application/json" \
  -d '{"key_alias":"test-allow","metadata":{"allowed_ips":["192.168.1.0/24"]}}'
```

四情境执行与预期：

```bash
BODY='{"model":"<任一可用模型>","messages":[{"role":"user","content":"ping"}],"max_tokens":5}'

# A. 不在名单 → 403，错误信息带真实来源 IP
curl -s -w "\nHTTP:%{http_code}\n" $BASE/v1/chat/completions \
  -H "Authorization: Bearer $TKA" -H "Content-Type: application/json" -d "$BODY"

# B. 伪造 XFF 假装在名单 → 仍 403（v2 默认不信任 XFF）
curl -s -w "\nHTTP:%{http_code}\n" $BASE/v1/chat/completions \
  -H "Authorization: Bearer $TKA" -H "Content-Type: application/json" \
  -H "X-Forwarded-For: 203.0.113.5" -d "$BODY"

# D. 在名单内 → 200
curl -s -o /dev/null -w "HTTP:%{http_code}\n" $BASE/v1/chat/completions \
  -H "Authorization: Bearer $TKD" -H "Content-Type: application/json" -d "$BODY"
```

验收标准：A=403（消息含真实 IP）、B=403（仍是真实 IP，证明伪造无效）、D=200。三个都对，白名单才算「实际生效」。

### 步骤 6：清理测试资产

```bash
# /key/delete 可直接传 token 的 sha256 hash（不需要明文）
curl -s -X POST http://<proxy>:4000/key/delete \
  -H "Authorization: Bearer $MASTER_KEY" -H "Content-Type: application/json" \
  -d '{"keys": ["<sha256-hash-A>", "<sha256-hash-D>"]}'
```

返回 `{"deleted_keys": [...]}` 即成功。**删完务必回 DB 查一次**确认两笔已消失——API 在容器重启窗口可能静默失败。

---

## 故障排查表

| 症状 | 根因 | 处置 |
|---|---|---|
| 所有请求都 200，白名单像没装 | guardrail 没进 callback 链：① 只改了 yaml / `LiteLLM_Config`；② 被 30s reconcile skip（看 `skipping guardrail` 日志） | 走 DB 表注册 + 补补丁 A |
| 绑定 key 全 403 `Unable to determine client IP` | 补丁 B 缺失/丢失，`client_host` 为空（fail-closed 正常表现） | 重打补丁 B |
| 403 但 IP 显示成反代 IP | LiteLLM 在反代后面，peer 是反代 | guardrail 参数加 `trust_x_forwarded_for: true`（前提：反代你会覆写 XFF），或反代层做 ACL |
| `10.0.0.0/8` 绑定不生效，单 IP 却生效 | 用了框架死码 `_check_valid_ip`（精确比对） | 确认 hook 自己用 `ipaddress` 实作 CIDR |
| 日志每 30s `skipping guardrail ... Please pass the config_file_path` | 补丁 A 丢失（容器重建） | 重打补丁 A；长期做 volume 挂载 |
| `/guardrails/list` 回空但功能正常 | 该端点语义不可靠 | 以日志与实测矩阵为准 |
| 改模块代码不生效 | guardrail 只在 reconcile/重启时 import | `podman restart` 后再测 |

## 远端排错小技巧（本次验证沉淀）

- **判断 hook 有没有被执行，用「注入 print + 重启」实测，不要靠推测**——本轮三个坑全是探针（GRDBG/IPDBG 分级探针带 traceback）挖出来的，日志和端点都会骗人
- 远程 grep 时 `--include=*.py` 的 glob 会被远端 shell 展开导致结果恒空，务必加引号 `--include='*.py'` 或改 `grep -rln`
- psql 执行多行 JSONB 一律「本機 .sql → scp → 容器 cp → `psql -f`」，内嵌转义必炸
- 清理探针后先 `python3 -c "import 目标模块"` 验证语法再重启，避免把 syntax error 带上线

## 运维注意事项汇总

1. **镜像层补丁的重建风险**：registry 与 pre_call_utils 两处补丁在容器重建/image 升级后消失。写入 runbook，或改用 volume 挂载 patch 后的文件；也可关注上游版本是否修复 DB-init 的 `config_file_path` 问题。
2. **停用方式**：`UPDATE "LiteLLM_GuardrailsTable" SET status='inactive', updated_at=NOW() WHERE guardrail_name='virtual-key-ip-allowlist';`（下个 reconcile 生效）——不需要拆模块。
3. **给正式 key 上白名单**：`POST /key/update` 传 `{"key": "...", "metadata": {"allowed_ips": ["..."]}}`。先用自己的网段测 D 情境再收紧，避免把自己锁在门外。
4. **默认值安全**：本实作 fail-closed（抽不到 IP 就拒），若业务宁可放行也要显式改写，不建议。

## 结语

LiteLLM 的 guardrail 子系统在 1.108 世代有多条「看起来能配置、实际不生效」的死路（yaml guardrails 段、`LiteLLM_Config`、`_check_valid_ip`、`/guardrails/list`），真正生效的只有一条 DB→reconcile→callback 链，且 DB-init 自定义 code guardrail 还带着两个必须手工修补的缺陷。把本篇的验证矩阵当作回归测试清单：任何 LiteLLM 升级或容器重建后，跑一遍 A/B/D 三情境（约两分钟），就能确定白名单还在保护你。

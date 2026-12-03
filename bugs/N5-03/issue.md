### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 Sandbox

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

> 行号对应 develop `96e734d91`。

#### 现象

`runtime: lite`、`network.mode: isolated` 的 policy 中写 `allowed_ips: ["1.1.1.0/24"]`（README 第 485 行：allowed_ips 为 CIDR 规则），沙箱创建成功（READY），但沙箱内访问 1.1.1.1 等网段内任何主机都被 enclio 代理拒绝；唯一被放行的是几乎不会是主机的 `1.1.1.0`。IPv6 条目（如 `2606:4700:4700::1111/128`）则被静默丢弃，创建同样成功。用户看到的是"策略允许但连不上"，没有任何创建期报错。

#### 触发条件

1. jiuwenbox policy 顶层 `runtime: lite`，`network.mode: isolated`。
2. `network.egress.allowed_ips` 含前缀长度 < 32 的公网 IPv4 CIDR，或含 IPv6 条目（同时还有其他可用条目使 allow-list 非空）。

#### 根因

`jiuwenbox/src/jiuwenbox/server/runtime/lite.py:504-536` `_endpoints_from_egress`：

```python
for cidr in egress.allowed_ips or ():
    address = str(cidr).split("/", 1)[0]
    if ":" in address or address in ("0.0.0.0", "::"):
        continue  # engine endpoints are IPv4 hosts
    if _ip_is_blocked(address, egress.blocked_ips):
        continue
    out.extend(Endpoint(kind="ip", address=address, port=p) for p in ports)
```

直接丢掉前缀长度，把网段当成单个主机；IPv6 被 `continue` 掉。enclio 代理只放行精确的 `(kind, address, port)`（`enclio/_proxy.py` `connect_endpoint`: `if target not in rules: raise PermissionError`）。`check_deployment` 的 compile_plan 预检只校验 `1.1.1.0` 是公网地址，所以不会在创建期失败——与该文件"不能 fail 在首次 exec、要在 create 时明确拒绝"的设计意图（:582-600 注释）相悖。`blocked_ips` 优先级判断也只看网络地址，同样不准确。

#### 最小复现脚本

在仓库根目录保存为 `N5-03_lite-cidr-allowlist-collapses.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=jiuwenbox/src:. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N5-03_lite-cidr-allowlist-collapses.py
```

<details><summary>N5-03_lite-cidr-allowlist-collapses.py</summary>

```python
"""N5-03 spike: Lite runtime turns an allowed_ips CIDR into its network address.

Uses the real LiteRuntime policy translation (to_sandbox_policy) and the real
create-time preflight (check_deployment -> enclio compile_plan). The enclio
proxy admits a connection only when (kind, address, port) is in that exact
endpoint set (enclio/_proxy.py connect_endpoint).

Run: cd <tree> && PYTHONPATH=<tree>/jiuwenbox/src <python> <this file>
"""
import shutil
import sys
import tempfile

from jiuwenbox.enclio import Deployment, Mount
from jiuwenbox.models.policy import SecurityPolicy
from jiuwenbox.server.runtime.lite import check_deployment, to_sandbox_policy

BWRAP = shutil.which("bwrap") or "/usr/bin/bwrap"


def main() -> int:
    failed = False
    root = tempfile.mkdtemp()
    dep = Deployment(bwrap=BWRAP, runtime_mounts=(Mount("/usr", "/usr", mode="ro"),),
                     allow_host_network=True, backing_root=root)
    net = ".".join(("1", "1", "1"))  # public range
    spec = SecurityPolicy.model_validate({
        "version": 1, "name": "cidr", "environment": {}, "cgroup": {},
        "filesystem_policy": {"bind_mounts": []},
        "network": {"mode": "isolated", "egress": {
            "default": "deny", "allowed_ips": [f"{net}.0/24"], "allowed_ports": [443],
        }},
    })
    policy = to_sandbox_policy(spec, "s1", None, dep)
    endpoints = {(e.kind, e.address, e.port) for e in policy.network.endpoints}
    print("policy allowed_ips:", spec.network.egress.allowed_ips)
    print("engine endpoints:", sorted(endpoints))
    try:
        check_deployment(policy, dep)
        print("create-time preflight: accepted (sandbox would become READY)")
        accepted = True
    except Exception as exc:  # noqa: BLE001
        print("create-time preflight rejected:", exc)
        accepted = False
    host_in_range = ("ip", f"{net}.1", 443)
    if accepted and host_in_range not in endpoints:
        print(f"FAIL: {net}.1:443 is inside the allowed /24 but is not an allowed endpoint; "
              f"only the network address {net}.0 is")
        failed = True
    else:
        print("OK: CIDR either expanded or rejected at create")

    v6 = SecurityPolicy.model_validate({
        "version": 1, "name": "v6", "environment": {}, "cgroup": {},
        "filesystem_policy": {"bind_mounts": []},
        "network": {"mode": "isolated", "egress": {
            "default": "deny", "allowed_domains": ["api.example.com"],
            "allowed_ips": ["2606:4700:4700::1111/128"], "allowed_ports": [443],
        }},
    })
    p6 = to_sandbox_policy(v6, "s2", None, dep)
    check_deployment(p6, dep)
    addrs = [e.address for e in p6.network.endpoints]
    print("v6 policy endpoints:", addrs)
    if not any(":" in a for a in addrs):
        print("FAIL: IPv6 allowed_ips entry silently dropped while create succeeds")
        failed = True
    return 1 if failed else 0


if __name__ == "__main__":
    sys.exit(main())
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N5-03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-03-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）；jiuwenbox 源码在 `jiuwenbox/src`
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

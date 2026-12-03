> 行号对应 develop `96e734d91`。

### 现象

`runtime: lite`、`network.mode: isolated` 的 policy 中写 `allowed_ips: ["1.1.1.0/24"]`（README 第 485 行：allowed_ips 为 CIDR 规则），沙箱创建成功（READY），但沙箱内访问 1.1.1.1 等网段内任何主机都被 enclio 代理拒绝；唯一被放行的是几乎不会是主机的 `1.1.1.0`。IPv6 条目（如 `2606:4700:4700::1111/128`）则被静默丢弃，创建同样成功。用户看到的是"策略允许但连不上"，没有任何创建期报错。

### 触发条件

1. jiuwenbox policy 顶层 `runtime: lite`，`network.mode: isolated`。
2. `network.egress.allowed_ips` 含前缀长度 < 32 的公网 IPv4 CIDR，或含 IPv6 条目（同时还有其他可用条目使 allow-list 非空）。

### 根因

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

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N5-03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-03-bug.png)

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

推理隐私代理运行时，调用 `PUT /api/v1/proxies/{name}` 更新任意一条路由（如轮换 api_key、改 target），接口返回 200、`state=running`，`GET /proxies` 里所有路由也都是 `running`；但此后发往代理端口的所有请求（不仅是被更新的那条，其它路由同样）都返回 `404 No route matched`。只有对每条路由先 stop 再 start（或重启服务）才能恢复。

#### 触发条件

1. policy 配置 `inference_privacy_proxies.listen_port > 0`，启动时 `load_from_policy` 创建并 start 全部路由（或通过 API start 过路由）。
2. 对任一路由调用 `PUT /api/v1/proxies/{name}`。

#### 根因

`jiuwenbox/src/jiuwenbox/proxy/inference_privacy_proxy_manager.py:480-517`（develop HEAD）：

```python
was_running = global_instance.state == ProxyState.RUNNING
if was_running:
    ...
    await global_instance.proxy.stop()
    global_instance.proxy = None
...
if was_running:
    proxy = InferencePrivacyProxy(global_instance.config, log_callback=global_instance.add_log)
    await proxy.start()
    global_instance.proxy = proxy
    global_instance.state = ProxyState.RUNNING
```

路由是否转发由 `InferencePrivacyProxy._enabled_routes`（`inference_privacy_proxy.py:123,135-150,189-190`）决定，只在 `start_proxy` 里 `enable_route()` 加入。`update_proxy` 新建的 proxy 实例 `_enabled_routes` 为空，又没有按 `route_states` 中为 RUNNING 的路由重新 `enable_route`，于是 `_match_route` 对任何路径都返回 None。`route_states` 不变，API 继续报告 running。

#### 最小复现脚本

在仓库根目录保存为 `N5-04_proxy-update-disables-all-routes.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=jiuwenbox/src:. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N5-04_proxy-update-disables-all-routes.py
```

<details><summary>N5-04_proxy-update-disables-all-routes.py</summary>

```python
"""N5-04 spike: PUT /api/v1/proxies/{name} on a running proxy stops all forwarding.

update_proxy restarts the global listener with a fresh InferencePrivacyProxy whose
enabled-route set is empty, while every route keeps reporting state=running.
Drives the real REST router and the real listener; a local HTTP server stands in
for the upstream endpoint.

Run: cd <tree> && PYTHONPATH=<tree>/jiuwenbox/src <python> <this file>
"""
import asyncio
import socket
import sys

from fastapi import FastAPI
import httpx

from jiuwenbox.models.policy import InferencePrivacyProxyPolicy, ProxyRouteEntry
from jiuwenbox.proxy.inference_privacy_proxy_manager import get_proxy_manager
from jiuwenbox.server.routes import proxy as proxy_routes


def free_port() -> int:
    with socket.socket() as s:
        s.bind(("127.0.0.1", 0))
        return s.getsockname()[1]


async def main() -> int:
    async def handle(reader, writer):
        await reader.read(65536)
        body = b"upstream-ok"
        writer.write(b"HTTP/1.1 200 OK\r\nContent-Length: %d\r\nConnection: close\r\n\r\n" % len(body) + body)
        await writer.drain()
        writer.close()

    up = await asyncio.start_server(handle, "127.0.0.1", 0)
    target = f"http://127.0.0.1:{up.sockets[0].getsockname()[1]}"
    port = free_port()
    mgr = get_proxy_manager()
    mgr.reset()
    await mgr.load_from_policy(InferencePrivacyProxyPolicy(
        listen_port=port, listen_host="127.0.0.1",
        routes=[ProxyRouteEntry(path_prefix="/openai", target_endpoint=target),
                ProxyRouteEntry(path_prefix="/other", target_endpoint=target)],
    ))
    app = FastAPI()
    app.include_router(proxy_routes.router, prefix="/api/v1")
    api = httpx.AsyncClient(transport=httpx.ASGITransport(app=app), base_url="http://box")
    direct = httpx.AsyncClient(base_url=f"http://127.0.0.1:{port}", timeout=5)

    before = (await direct.get("/other/v1/models")).status_code
    print("before update: /other ->", before)
    r = await api.put("/api/v1/proxies/openai", json={
        "path_prefix": "/openai", "target_endpoint": target, "api_key": "sk-rotated",
    })
    print("PUT /proxies/openai:", r.status_code, r.json())
    states = {p["name"]: p["state"] for p in (await api.get("/api/v1/proxies")).json()}
    after_openai = await direct.get("/openai/v1/models")
    after_other = await direct.get("/other/v1/models")
    print("reported states:", states)
    print("after update: /openai ->", after_openai.status_code, after_openai.text[:40])
    print("after update: /other  ->", after_other.status_code, after_other.text[:40])
    failed = (before == 200 and states.get("openai") == "running"
              and (after_openai.status_code != 200 or after_other.status_code != 200))
    inst = mgr.get_global_instance()
    if inst and inst.proxy:
        await inst.proxy.stop()
    up.close()
    await api.aclose()
    await direct.aclose()
    if failed:
        print("FAIL: routes report 'running' but the restarted listener forwards nothing (404)")
        return 1
    print("OK: routes keep forwarding after update")
    return 0


if __name__ == "__main__":
    sys.exit(asyncio.run(main()))
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N5-04 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-04-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）；jiuwenbox 源码在 `jiuwenbox/src`
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

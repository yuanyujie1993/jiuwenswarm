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

1. 删除一条运行中的路由（如 `/openai`）后，再用 `POST /api/v1/proxies` 以同一 path_prefix 新建路由：接口返回 `state: stopped`，`GET /proxies/openai` 也是 `stopped`，但发往 `/openai/...` 的请求已经被转发到新 target 并注入新 api_key。运维以为路由未启用，实际流量已放行。
2. 删除一条运行中的路由后，把剩余路由全部 stop：全局代理监听端口仍在运行（`route_states` 中已删路由仍为 RUNNING，被计入启用数）。

#### 触发条件

policy 启用 `inference_privacy_proxies`（listen_port>0），至少两条路由（删除最后一条路由是另一个问题，单独修复），其中被删除的那条处于 running。

#### 根因

`jiuwenbox/src/jiuwenbox/proxy/inference_privacy_proxy_manager.py:530-560` `delete_proxy` 只做：

```python
global_instance.config.routes.pop(route_idx)
global_instance.add_log(f"Deleted route: {name}")
```

- 没有调用 `global_instance.proxy.disable_route(path_prefix)`：运行中的 `InferencePrivacyProxy._enabled_routes` 里仍有该 prefix。由于 live proxy 与 manager 共享同一个 `config` 对象（`start_proxy` :377 `InferencePrivacyProxy(global_instance.config, ...)`），`create_proxy` 把同名路由 append 回 `config.routes`（:308-318）后，`_match_route`（`inference_privacy_proxy.py:189-190`）立刻命中并转发，而 `create_proxy` 写入的 route state 是 STOPPED。
- 没有 `route_states.pop(name)`：`get_enabled_route_count()`（:191-192）继续把已删路由算作 RUNNING，`stop_proxy` 中 `enabled_count == 0` 的停监听分支（:434-441）永远不触发。

#### 最小复现脚本

在仓库根目录保存为 `N5-01_deleted-proxy-route-stays-enabled.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=jiuwenbox/src:. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N5-01_deleted-proxy-route-stays-enabled.py
```

<details><summary>N5-01_deleted-proxy-route-stays-enabled.py</summary>

```python
"""N5-01 spike: deleting a proxy route leaves it enabled in the live proxy.

Drives the real jiuwenbox proxy REST routes (FastAPI router) and the real
InferencePrivacyProxy listener on 127.0.0.1. A local HTTP server stands in for
the upstream model endpoint.

Run: cd <tree> && PYTHONPATH=<tree>/jiuwenbox/src <python> <this file>
"""
import asyncio
import socket
import sys

from fastapi import FastAPI
import httpx

from jiuwenbox.proxy.inference_privacy_proxy import InferencePrivacyProxyConfig
from jiuwenbox.proxy.inference_privacy_proxy_manager import build_proxy_route, get_proxy_manager
from jiuwenbox.models.policy import ProxyRouteEntry
from jiuwenbox.server.routes import proxy as proxy_routes


def free_port() -> int:
    with socket.socket() as s:
        s.bind(("127.0.0.1", 0))
        return s.getsockname()[1]


async def upstream_server(hits: list):
    async def handle(reader, writer):
        data = await reader.read(65536)
        hits.append(data.split(b"\r\n", 1)[0].decode())
        body = b"upstream-ok"
        writer.write(b"HTTP/1.1 200 OK\r\nContent-Length: %d\r\nConnection: close\r\n\r\n" % len(body) + body)
        await writer.drain()
        writer.close()
    return await asyncio.start_server(handle, "127.0.0.1", 0)


async def main() -> int:
    failed = False
    hits: list = []
    up = await upstream_server(hits)
    up_port = up.sockets[0].getsockname()[1]
    listen_port = free_port()

    mgr = get_proxy_manager()
    mgr.reset()
    # Startup state as produced by a policy with listen_port > 0 and two routes.
    routes = [
        build_proxy_route(ProxyRouteEntry(path_prefix="/openai", target_endpoint=f"http://127.0.0.1:{up_port}")),
        build_proxy_route(ProxyRouteEntry(path_prefix="/keep", target_endpoint=f"http://127.0.0.1:{up_port}")),
    ]
    await mgr.create_proxy("default", InferencePrivacyProxyConfig(listen_port=listen_port, routes=routes))
    await mgr.start_proxy("openai")
    await mgr.start_proxy("keep")

    app = FastAPI()
    app.include_router(proxy_routes.router, prefix="/api/v1")
    api = httpx.AsyncClient(transport=httpx.ASGITransport(app=app), base_url="http://box")
    direct = httpx.AsyncClient(base_url=f"http://127.0.0.1:{listen_port}", timeout=5)

    r = await api.delete("/api/v1/proxies/openai")
    print("delete openai:", r.status_code, r.json())
    r = await api.post("/api/v1/proxies", json={
        "path_prefix": "/openai", "target_endpoint": f"http://127.0.0.1:{up_port}", "api_key": "sk-new",
    })
    print("re-create openai:", r.status_code, r.json())
    state = (await api.get("/api/v1/proxies/openai")).json()["state"]
    print("reported state of re-created route:", state)

    hits.clear()
    resp = await direct.get("/openai/v1/models")
    print("request to re-created route:", resp.status_code, resp.text[:40], "upstream hits:", hits)
    if state == "stopped" and resp.status_code == 200 and hits:
        print("FAIL: route reported 'stopped' is forwarding traffic (stale enabled prefix survived delete)")
        failed = True
    else:
        print("OK: re-created route is not forwarded while stopped")

    # Second symptom: stopping every remaining route should stop the listener.
    await api.post("/api/v1/proxies/keep/stop")
    await api.post("/api/v1/proxies/openai/stop")
    inst = mgr.get_global_instance()
    print("route_states after stopping all routes:", {k: v.value for k, v in inst.route_states.items()})
    # Delete-then-stop path: delete a running route, stop the others.
    await api.post("/api/v1/proxies/openai/start")
    await api.post("/api/v1/proxies/keep/start")
    await api.delete("/api/v1/proxies/openai")
    await api.post("/api/v1/proxies/keep/stop")
    inst = mgr.get_global_instance()
    listening = inst.proxy is not None and inst.proxy.is_running
    print("states:", {k: v.value for k, v in inst.route_states.items()}, "listener running:", listening)
    if listening:
        print("FAIL: all remaining routes stopped but global listener keeps running (deleted route still counted RUNNING)")
        failed = True
    else:
        print("OK: listener stopped after all routes stopped")

    if inst.proxy is not None:
        await inst.proxy.stop()
    up.close()
    await api.aclose()
    await direct.aclose()
    return 1 if failed else 0


if __name__ == "__main__":
    sys.exit(asyncio.run(main()))
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N5-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-01-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）；jiuwenbox 源码在 `jiuwenbox/src`
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

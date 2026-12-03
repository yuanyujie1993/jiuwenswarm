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

policy 已启用推理隐私代理（`listen_port > 0`），运维通过 API 删除了当前唯一的路由（例如准备换成另一条）。之后 `POST /api/v1/proxies` 返回 `503 Proxy service is not started`，`GET /api/v1/proxies` 也是 503。README 写明"Creating routes via API requires valid listen_host and listen_port > 0"，而 policy 中这两项仍然有效；只有重启 jiuwenbox 才能恢复热插拔。

#### 触发条件

1. policy `inference_privacy_proxies.listen_port > 0` 且至少一条路由（启动时 `load_from_policy` 创建全局代理）。
2. 通过 `DELETE /api/v1/proxies/{name}` 删掉最后一条路由。
3. 再调用 `POST /api/v1/proxies`。

#### 根因

- `jiuwenbox/src/jiuwenbox/proxy/inference_privacy_proxy_manager.py:548-558`：路由清空时 `del self._proxies["default"]`，listen_host/listen_port 随实例一起丢失（policy 中的值只在启动时 `load_from_policy` 读取一次，`server/proxy_manager.py:48-49`）。
- `jiuwenbox/src/jiuwenbox/server/routes/proxy.py:69-82`：`_require_proxy_service()` 以 `_proxies["default"]` 是否存在判断服务是否启动，全部管理接口（含 create）直接 503。即使绕过该检查，路由层构造的 `InferencePrivacyProxyConfig(routes=[...])` 默认 `listen_port=0`（`inference_privacy_proxy.py:106`），`create_proxy` 也会拒绝（:292-296）。

#### 最小复现脚本

在仓库根目录保存为 `N5-02_last-proxy-route-delete-blocks-readd.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=jiuwenbox/src:. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N5-02_last-proxy-route-delete-blocks-readd.py
```

<details><summary>N5-02_last-proxy-route-delete-blocks-readd.py</summary>

```python
"""N5-02 spike: deleting the last proxy route makes the proxy API unusable.

Startup state comes from the real ``load_from_policy`` with listen_port > 0
(the documented way to enable proxies). After DELETE of the only route,
POST /api/v1/proxies is rejected with 503 until the server restarts, although
the policy still enables the proxy.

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
    mgr = get_proxy_manager()
    mgr.reset()
    port = free_port()
    cfg = InferencePrivacyProxyPolicy(
        listen_port=port, listen_host="127.0.0.1",
        routes=[ProxyRouteEntry(path_prefix="/openai", target_endpoint="http://127.0.0.1:9")],
    )
    await mgr.load_from_policy(cfg)

    app = FastAPI()
    app.include_router(proxy_routes.router, prefix="/api/v1")
    api = httpx.AsyncClient(transport=httpx.ASGITransport(app=app), base_url="http://box")

    r = await api.get("/api/v1/proxies")
    print("list before:", r.status_code, [p["name"] for p in r.json()])
    r = await api.post("/api/v1/proxies", json={"path_prefix": "/other", "target_endpoint": "http://127.0.0.1:9"})
    print("add second route while one exists:", r.status_code)
    await api.delete("/api/v1/proxies/other")
    r = await api.delete("/api/v1/proxies/openai")
    print("delete last route:", r.status_code, r.json())
    r = await api.post("/api/v1/proxies", json={"path_prefix": "/openai", "target_endpoint": "http://127.0.0.1:9"})
    print("re-add after deleting last route:", r.status_code, r.json())
    r2 = await api.get("/api/v1/proxies")
    print("list after:", r2.status_code, r2.json())
    await api.aclose()
    inst = mgr.get_global_instance()
    if inst is not None and inst.proxy is not None:
        await inst.proxy.stop()
    if r.status_code != 201:
        print(f"FAIL: proxy still enabled by policy (listen_port={port}) but adding a route returns {r.status_code}; "
              "only a server restart recovers")
        return 1
    print("OK: route can be re-added after deleting the last one")
    return 0


if __name__ == "__main__":
    sys.exit(asyncio.run(main()))
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N5-02 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-02-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）；jiuwenbox 源码在 `jiuwenbox/src`
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

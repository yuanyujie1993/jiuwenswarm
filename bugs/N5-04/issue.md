> 行号对应 develop `96e734d91`。

### 现象

推理隐私代理运行时，调用 `PUT /api/v1/proxies/{name}` 更新任意一条路由（如轮换 api_key、改 target），接口返回 200、`state=running`，`GET /proxies` 里所有路由也都是 `running`；但此后发往代理端口的所有请求（不仅是被更新的那条，其它路由同样）都返回 `404 No route matched`。只有对每条路由先 stop 再 start（或重启服务）才能恢复。

### 触发条件

1. policy 配置 `inference_privacy_proxies.listen_port > 0`，启动时 `load_from_policy` 创建并 start 全部路由（或通过 API start 过路由）。
2. 对任一路由调用 `PUT /api/v1/proxies/{name}`。

### 根因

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

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N5-04 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-04-bug.png)

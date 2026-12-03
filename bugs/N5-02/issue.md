> 行号对应 develop `96e734d91`。

### 现象

policy 已启用推理隐私代理（`listen_port > 0`），运维通过 API 删除了当前唯一的路由（例如准备换成另一条）。之后 `POST /api/v1/proxies` 返回 `503 Proxy service is not started`，`GET /api/v1/proxies` 也是 503。README 写明"Creating routes via API requires valid listen_host and listen_port > 0"，而 policy 中这两项仍然有效；只有重启 jiuwenbox 才能恢复热插拔。

### 触发条件

1. policy `inference_privacy_proxies.listen_port > 0` 且至少一条路由（启动时 `load_from_policy` 创建全局代理）。
2. 通过 `DELETE /api/v1/proxies/{name}` 删掉最后一条路由。
3. 再调用 `POST /api/v1/proxies`。

### 根因

- `jiuwenbox/src/jiuwenbox/proxy/inference_privacy_proxy_manager.py:548-558`：路由清空时 `del self._proxies["default"]`，listen_host/listen_port 随实例一起丢失（policy 中的值只在启动时 `load_from_policy` 读取一次，`server/proxy_manager.py:48-49`）。
- `jiuwenbox/src/jiuwenbox/server/routes/proxy.py:69-82`：`_require_proxy_service()` 以 `_proxies["default"]` 是否存在判断服务是否启动，全部管理接口（含 create）直接 503。即使绕过该检查，路由层构造的 `InferencePrivacyProxyConfig(routes=[...])` 默认 `listen_port=0`（`inference_privacy_proxy.py:106`），`create_proxy` 也会拒绝（:292-296）。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N5-02 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-02-bug.png)

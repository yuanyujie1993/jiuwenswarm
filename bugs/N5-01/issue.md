> 行号对应 develop `96e734d91`。

### 现象

1. 删除一条运行中的路由（如 `/openai`）后，再用 `POST /api/v1/proxies` 以同一 path_prefix 新建路由：接口返回 `state: stopped`，`GET /proxies/openai` 也是 `stopped`，但发往 `/openai/...` 的请求已经被转发到新 target 并注入新 api_key。运维以为路由未启用，实际流量已放行。
2. 删除一条运行中的路由后，把剩余路由全部 stop：全局代理监听端口仍在运行（`route_states` 中已删路由仍为 RUNNING，被计入启用数）。

### 触发条件

policy 启用 `inference_privacy_proxies`（listen_port>0），至少两条路由（删除最后一条会走 N5-02 的路径），其中被删除的那条处于 running。

### 根因

`jiuwenbox/src/jiuwenbox/proxy/inference_privacy_proxy_manager.py:530-560` `delete_proxy` 只做：

```python
global_instance.config.routes.pop(route_idx)
global_instance.add_log(f"Deleted route: {name}")
```

- 没有调用 `global_instance.proxy.disable_route(path_prefix)`：运行中的 `InferencePrivacyProxy._enabled_routes` 里仍有该 prefix。由于 live proxy 与 manager 共享同一个 `config` 对象（`start_proxy` :377 `InferencePrivacyProxy(global_instance.config, ...)`），`create_proxy` 把同名路由 append 回 `config.routes`（:308-318）后，`_match_route`（`inference_privacy_proxy.py:189-190`）立刻命中并转发，而 `create_proxy` 写入的 route state 是 STOPPED。
- 没有 `route_states.pop(name)`：`get_enabled_route_count()`（:191-192）继续把已删路由算作 RUNNING，`stop_proxy` 中 `enabled_count == 0` 的停监听分支（:434-441）永远不触发。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N5-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-01-bug.png)

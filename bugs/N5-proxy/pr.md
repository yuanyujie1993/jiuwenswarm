**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problems:
- Deleting a running route left its prefix enabled on the live listener
  and its state counted as RUNNING: a route re-created under the same
  prefix forwarded traffic (with its new api_key) while reported stopped,
  and stopping the remaining routes no longer stopped the listener (also
  when the deleted route was the only running one).
- Deleting the last route removed the global proxy instance, and a policy
  with listen_port > 0 but no valid routes never created one, so
  POST /api/v1/proxies returned 503 until restart.
- Updating a route on a running proxy restarted the listener with an empty
  enabled-route set, so every route answered 404 while reported running;
  the restart also affected other routes' connections.
- Stopping the listener did not handle established tunnels: on Python
  3.12+ stop_proxy, update_proxy and deleting the last route hung under
  the manager lock while a client held an idle keep-alive connection or a
  response was streaming; on Python 3.11 stop returned but the tunnels kept
  forwarding.
- After updating or stopping a route, or deleting and re-creating its
  prefix, pooled connections already bound to that prefix kept tunnelling
  to the old upstream with the old key, and its cached TLS context was
  reused.

Root causes: delete_proxy only removed the route from the config shared
with the live listener and dropped the global instance when no routes
remained; load_from_policy skipped the instance without valid routes;
update_proxy rebuilt the listener instead of updating the route;
stop_proxy only disabled the prefix for new connections;
InferencePrivacyProxy.stop() awaited Server.wait_closed() without closing
connections, which waits for handlers that only finish on client EOF on
3.12+ and returns at once on 3.11; the proxy is a raw byte tunnel after the
first request and kept no per-route connection state.

Fixes: delete_proxy disables the prefix, resets the route (TLS cache and
its own connections), drops its state, stops the listener like stop_proxy
when no enabled route remains, and keeps a stopped global instance when the
last route is removed; load_from_policy creates an empty stopped instance
when the policy enables the proxy without valid routes (no configuration
still returns 503); update_proxy replaces the route in place and stop_proxy
also resets the route, closing only that route's connections and leaving
other routes and their in-flight requests untouched. The proxy tracks
connection handlers and per-route client/upstream writers; stop() closes
the listening socket, aborts every connection and waits with a bounded
timeout, cancelling leftovers; handlers started after stop close their
writer; tunnels close their upstream writer when done.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号 1>
Fixes #<Issue 编号 2>
Fixes #<Issue 编号 3>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`jiuwenbox/tests/unit/test_inference_privacy_proxy_stop.py`, `jiuwenbox/tests/unit/test_proxy_manager_delete_clears_route_state.py`, `jiuwenbox/tests/unit/test_proxy_manager_readd_after_last_delete.py`, `jiuwenbox/tests/unit/test_proxy_manager_update_keeps_routes.py`
- 结果：41 个通过（35 个在修复前失败）；三个问题的复现脚本在 develop 上失败、在本分支上通过；随机并发生命周期测试（增、改、删、启、停，后台持续 keep-alive 和流式请求，40 个种子）0 违规：路由被删除、停止或更新后，旧上游和旧 key 不再收到请求，状态始终一致，每次接口调用约 2s 内返回；其它路由上有流式响应时更新一条路由，PUT 立即返回，流完整结束；前缀相近的路由（如 `/ab`）不受影响；`-X dev -W error::ResourceWarning` 下全部通过；jiuwenbox 已有单元测试与集成测试结果与 develop 相同；改动行与分支覆盖 100%。
- 行为变化与已知遗留：代理按连接选择路由后只转发字节，无法识别请求边界。因此：更新、删除或停止一条路由时，会关闭这条路由已有的连接，其上正在进行的请求（含流式响应）会被中断，客户端需重新建连，其它路由不受影响；停止最后一条启用的路由、删除后没有启用路由或服务退出时，会在约 2s 内关停监听并中断其上所有请求（develop 在 Python 3.12+ 上会一直挂起并持有 manager 锁，在 3.11 上已建立的连接会在停止后继续转发）。

修复后在本分支上运行三个问题的复现脚本与新增回归用例：

![N5-proxy 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-proxy-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

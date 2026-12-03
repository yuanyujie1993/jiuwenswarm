**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: with the inference privacy proxy enabled by policy, deleting the only route, or starting with no valid routes, made every proxy management call, including POST /api/v1/proxies, return 503 until jiuwenbox was restarted. Stopping the listener (stop_proxy, update_proxy, deleting the last route) also hung while holding the manager lock whenever a client kept an idle keep-alive connection or a response was still streaming.

Root cause: delete_proxy removed the global proxy instance when no routes remained and load_from_policy created none without valid routes, losing the policy listen_host/listen_port that is only read at startup; the REST layer treats a missing instance as an unstarted service. InferencePrivacyProxy.stop() awaited Server.wait_closed(), which waits for connection handlers that only finish on client EOF.

Fix: keep the global instance (stopped, routes and runtime state reset) when the last route is deleted, and create an empty stopped instance when the policy enables the proxy without valid routes; a proxy that is not configured still returns 503. The proxy now tracks its connection handlers and client/upstream writers; stop() closes the listening socket, aborts every tracked connection, and waits for handlers with a bounded timeout, cancelling any that remain. Connections accepted right before stop() are dropped. A stopped listener therefore never keeps forwarding, and stop() always returns promptly.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`jiuwenbox/tests/unit/test_proxy_manager_readd_after_last_delete.py`, `jiuwenbox/tests/unit/test_inference_privacy_proxy_stop.py`
- 结果：20 个通过（17 个在修复前失败）；删除最后一条路由后可以重新添加并启动；policy 启用但没有有效路由时 POST 返回 201；有空闲长连接或流式响应时，stop 和删除最后一条路由在约 1s 内返回（develop 会一直挂起并持有 manager 锁）；随机并发生命周期测试 0 违规；jiuwenbox 已有测试结果与 develop 相同；改动行与分支覆盖 100%；复现脚本 通过。
- 已知遗留：行为变化：stop 最后一条启用的路由、删除最后一条路由或服务退出时，会中断该监听上正在进行的请求（含流式响应），关停最长约 2s。路由更新不重启监听的修复合入之前，update 仍会重启监听，因此也会中断其它路由上的请求。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N5-02 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-02-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

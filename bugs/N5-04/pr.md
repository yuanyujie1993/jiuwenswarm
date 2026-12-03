**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: PUT /api/v1/proxies/{name} on a running inference privacy proxy left every route reporting running while the restarted listener answered 404 for all paths. Restarting the whole listener also affected other routes: the update waited for all their connections to end, or cut their in-flight requests.

Root cause: update_proxy stopped the listener and built a new InferencePrivacyProxy whose enabled-route set starts empty, and never re-enabled the routes whose route_states were RUNNING.

Fix: replace the route object in the shared config and drop its cached TLS context instead of restarting. The live listener matches routes per new connection, so new connections use the updated route at once, the enabled set (keyed by the unchanged prefix) stays correct, and other routes and their in-flight requests are untouched. update_proxy keeps the route prefix and never changes the listen address, so no update needs a restart.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`jiuwenbox/tests/unit/test_proxy_manager_update_keeps_routes.py`
- 结果：6 个通过（5 个在修复前失败）；更新路由不再重启监听：其它路由上有流式响应时 PUT 约 0.01s 返回，流完整结束，被更新路由的新连接立即使用新 key（develop 会挂起到流结束，之后所有路由都被禁用）；更新 `skip_cert_verify` 后 TLS 上下文重建；与修改同一文件的另外两个代理路由修复合并后随机并发测试 0 违规；改动行与分支覆盖 100%；复现脚本 通过。
- 已知遗留：已建立的连接继续使用旧路由配置直到结束；`update_proxy` 原本就保留原 prefix，本 PR 不改变这一点。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N5-04 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-04-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

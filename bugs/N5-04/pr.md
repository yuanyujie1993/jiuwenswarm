**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: PUT /api/v1/proxies/{name} on a running inference privacy proxy left every route reporting running while the restarted listener answered 404 for all paths.

Root cause: update_proxy rebuilt the InferencePrivacyProxy instance, whose enabled-route set starts empty, and never re-enabled the routes whose route_states were RUNNING.

Fix: before starting the new listener, re-enable exactly the routes recorded as RUNNING. Stopped routes stay disabled.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`jiuwenbox/tests/unit/test_proxy_manager_update_keeps_routes.py`
- 结果：4 个通过（2 个在修复前失败）；与修改同一文件的另外两个代理路由修复合并后随机测试 0 违规；改动行与分支覆盖 100%；复现脚本 通过。
- 已知遗留：重启时端口被占用，路由仍显示 running，需先 stop 再 start（develop 既有）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N5-04 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-04-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

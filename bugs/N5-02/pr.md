**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: with the inference privacy proxy enabled by policy, deleting the only route made every later proxy management call, including POST /api/v1/proxies, return 503 until jiuwenbox was restarted.

Root cause: delete_proxy removed the global proxy instance when no routes remained, losing the policy listen_host/listen_port that is only read at startup, and the REST layer treats a missing instance as an unstarted service.

Fix: when the last route is deleted, stop the listener and reset route and runtime state but keep the global instance, so routes can be added and started again. A proxy that was never configured still returns 503.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`jiuwenbox/tests/unit/test_proxy_manager_readd_after_last_delete.py`
- 结果：新增用例在修复前失败、修复后通过；与修改同一文件的另外两个代理路由修复合并后三个 复现脚本 通过；改动行与分支覆盖 100%；复现脚本 通过。
- 已知遗留：见 B 文档。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N5-02 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-02-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

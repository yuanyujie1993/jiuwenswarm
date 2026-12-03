**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: after deleting a running route, a route re-created under the same prefix reported stopped but already forwarded traffic with its new api_key, and stopping every remaining route no longer stopped the global listener.

Root cause: delete_proxy only removed the route from config.routes. The live proxy shares that config and kept the prefix in its enabled set, and route_states kept counting the deleted route as RUNNING.

Fix: disable the removed prefix on the live proxy and drop its route state. The listener is not stopped inside delete_proxy, since awaiting proxy.stop() under the manager lock can block on idle keep-alive client connections.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`jiuwenbox/tests/unit/test_proxy_manager_delete_clears_route_state.py`
- 结果：6 个通过（4 个在修复前失败）；与修改同一文件的另外两个代理路由修复合并后，随机生命周期测试串行与并发各 150 组 0 违规；改动行与分支覆盖 100%；复现脚本 通过。
- 已知遗留：删除唯一 running 路由、其余已停止时监听保留，但不转发、不注入 key（与 develop 一致）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N5-01 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-01-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: a TUI config.set that changes YAML switches (e.g. permissions_enabled) together with model/embed fields returned CONFIG_SYNC_FAILED when the models/embed transaction failed, but the switches were already written to config.yaml and AgentServer never received AGENT_RELOAD_CONFIG, so it kept running on the old values.

Root cause: _schedule_config_reload was defined after the CONFIG_SYNC_FAILED branch, which returned without scheduling a reload; only the .env failure branch handled this partial failure.

Fix: define _schedule_config_reload before the models/embed transaction and call it in the CONFIG_SYNC_FAILED branch before responding, exactly like the .env failure branch. The reload stays fire-and-forget and is only scheduled when a YAML setter actually committed; the error response is unchanged.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/common/test_tui_config_set_partial_failure_reload.py`
- 结果：3 个通过（2 个在修复前失败）；相关 181 通过；与修改同一文件的 auto-harness 配置权限修复合并无冲突；改动行与分支覆盖 100%；复现脚本 通过。
- 已知遗留：无。函数定义前移是纯移动（`git diff --color-moved` 可见）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N4-04 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-04-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

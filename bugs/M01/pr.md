**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Cancelling a queued group-chat continuation ended its worker, so the
successor waiting on it started while the earlier run was still using the
private team session. The successor overwrote the stream task, the result
future and the private run record of the running team.

After its predecessor ends, a queued worker now checks under the existing
adjust lock which task owns the child session and keeps waiting while that
task is still running. Single and batch cancels are covered.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/server/test_group_task_continuation.py`
- 结果：新增参数化回归用例（单个与批量取消、`["C"]` 等）在 develop 上失败、修复后通过；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：无。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![M01 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M01-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

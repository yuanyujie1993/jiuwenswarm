**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: when a streamed session request filled its bounded buffer and the consumer disconnected, the producer blocked forever putting its terminal marker. It is the session work lane's current task, so every later request in that session never started, and stop could not match the already-terminal execution.

Root cause: RuntimeSessionCoordinator._run_stream always awaited queue.put(terminal_item) in the producer finally, assuming someone still reads the queue.

Fix: when the consumer exits abnormally it marks itself gone and drains the buffer before the existing cancellation, which wakes a producer blocked on put; the producer skips the terminal marker once the consumer is gone. The normal streaming path, ordering and backpressure are unchanged.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/runtime/test_runtime_session_coordinator.py`
- 结果：65 个通过；`tests/unit_tests/runtime` 1390 通过；4 个满缓冲区断开用例在修复前失败（带超时，不会卡住 CI）；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：数据源吞掉取消后继续产出并再次填满缓冲区时仍会阻塞，develop 同样如此。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N3-01 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-01-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

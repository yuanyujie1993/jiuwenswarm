**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: two REA install requests of the same kind arriving before the first runner ran both got the same job_id, but each started its own runner, so install_rea_base / install_enhanced_components ran twice concurrently on the same directory and both runners rewrote the job state.

Root cause: _create_job deduplicates on an active (queued/running) job and returns its snapshot, but the job stays queued until its runner first runs. _start_job started a runner whenever the snapshot was queued, which is also true for the reused job.

Fix: record job ids whose runner task was created in _JOB_RUNNER_IDS. _start_job checks and claims the id with no await in between and only then creates the task; the id is released when the runner task finishes. No new lock, no I/O, and the response payload is unchanged.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/gateway/test_rea_setup_handlers_job_dedupe.py`
- 结果：5 个通过（4 个在修复前失败）；`tests/unit_tests/gateway` 579 通过；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：无。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N4-01 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-01-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

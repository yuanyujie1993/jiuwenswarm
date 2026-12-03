**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: with SkillPack experience capture enabled, every captured Symphony run hashed every file of every member skill directly on the AgentServer event loop, stalling all other sessions in proportion to skill size.

Root cause: submit_evolution_and_notify called annotate_member_types, load_execution_disabled_skills, member_snapshot and trusted_session_user synchronously, unlike _prepare_skillpack_candidates which already uses asyncio.to_thread for the same snapshot.

Fix: run annotate_member_types via asyncio.to_thread, and run the disabled-skill read, member hashing and owner lookup in one asyncio.to_thread call through the read-only _trace_member_snapshot helper. CandidateScopeStore.record_trace and grant stay synchronous on the event loop exactly as before, so in-process writers remain serialized against the fail-fast file lock and no lock is added. The trace is still recorded before candidate review and notification.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/symphony/test_skillpack_tool.py`
- 结果：`tests/unit_tests/symphony` 439 通过；事件循环最长停顿从约 0.3s 降到 0.014s；改动行与分支覆盖 100%。
- 已知遗留：证据记录的小 JSON 写入和 fsync 有意留在事件循环上（与 develop 一致，避免锁竞争），所以 spike 中 `record_trace` 一行仍报 FAIL；哈希期间被取消时，本次运行失去沉淀资格，不会写坏数据。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N3-03 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-03-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

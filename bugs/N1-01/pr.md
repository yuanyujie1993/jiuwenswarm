**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: org.expert_teams.add read and wrote session metadata synchronously on the AgentServer event loop, including a sync_write=True update, so a slow disk or a backed-up metadata write queue stalled every other session's streaming, heartbeats and RPCs.

Root cause: in expert_team_batch.py, get_session_metadata (cache_bust), the three team_helpers session resolvers, update_session_metadata(sync_write=True) and the three persist_session_* read-modify-writes were called directly in coroutines, while the rest of the file already used asyncio.to_thread for its blocking calls.

Fix: run the reads through asyncio.to_thread. Run the two writes (update_session_metadata and one closure with the three persists, in the original order) through _write_off_loop, which starts the worker thread and, if the caller is cancelled while waiting, keeps waiting for that same write to finish before re-raising CancelledError. As on develop, a write therefore always completes before cancellation cleanup runs and before the session startup lock is released; a worker failure without cancellation propagates unchanged. No new lock and no lock reordering: develop already runs this code inside the session startup asyncio lock and already awaits other coroutines under it; the worker threads only take session_metadata's own threading locks.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/agentserver/test_expert_team_batch.py`, `tests/integration/test_expert_team_batch_owner.py`
- 结果：34 个通过；专家团与组织相关 9 个文件 248 通过；新增 5 个用例中取消与写入相关的在修复前失败；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：事件循环关闭（如 `asyncio.run` 收尾）时不再等待写入，但线程中的写入仍会完成，不产生半写数据。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N1-01 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N1-01-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

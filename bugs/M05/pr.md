**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

GroupTaskPolicyRail reset _delegated and _organization_decision only in
before_invoke, but steering input within the same round only triggers
on_user_message. When a member consumed another group message in the
same round (steering, or organization messages split off by
bind_consumed_group_turn), the previous message's flags carried over: a
reply to the next message was rejected as a post-delegation reply, or a
decided Owner's plain answer to the next message was never posted.

on_user_message now clears both flags when bind_consumed_group_turn binds
a new turn object, i.e. exactly when a new group message is consumed.
Resume, internal reminders and interrupt answers keep the current turn
and its flags, so behaviour within one message is unchanged.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/agents/swarm/test_group_turn.py`, `tests/agents/swarm/test_group_route.py`
- 结果：107 通过、1 跳过；两个泄漏用例在 develop 上失败；改动行与分支覆盖 100%。`tests/agents/swarm` 全量的 27 个失败在 develop 上完全相同，是原有失败。
- 已知遗留：接收新消息后，模型若仍就上一条已委派的任务发“处理中”确认，这条会被算作新消息的回复（develop 则一律拒绝，导致新消息拿不到回复）。原 spike 直接改写 `TURN_KEY`，不经过 `on_user_message`，所以仍报失败；改成走真实 `on_user_message` 的版本可以通过。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![M05 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M05-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

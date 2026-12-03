**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

acp_chat is a module-level tool singleton, but its @tool declaration did
not set stateless. openjiuwen therefore rewrote the shared card's id to
acp_chat_<owner> on each registration, and the code extra tools and the
code adapter handed the same card to every member: the last member to
register overwrote the id, and when one member was torn down it removed
the instance the other members still looked up, so their acp_chat calls
failed. Whether it happened depended on whether the deep adapter had
already marked the card stateless in the same process.

Declare it stateless=True, like user_todos. Its state (_clients/_locks)
is already process-wide per profile, its schema is constant, and
tool_info() is unchanged, so the model-visible tool and the prompt prefix
stay the same.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/agentserver/test_code_adapter_acp_chat_tool.py`, `tests/agents/swarm/test_swarm_assembly.py`
- 结果：3 个新用例在 develop 上失败、修复后通过；相关 9 个文件 454 通过；`test_swarm_assembly.py` 的 16 个失败在 develop 上完全相同，是原有失败；`tool_info()` 不变（prefix cache 不受影响）；spike 通过。
- 已知遗留：两个 swarm 用例依赖执行顺序：同进程中 deep 适配器先 `mark_stateless` 时，在 develop 上也会通过。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![M11 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M11-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

On first launch an organization instance gets its role text (Owner,
member silence or follow-up) baked into the leader prompt, and
enable_organization is fixed by the caller. When the instance was reused
in a later round with a different role, only the named sections were
swapped, so the model kept the earlier round's contradictory role
instruction. An instance first launched for a follow-up also stayed
organization-disabled and never got the org_* control tools. After a
restart, the instance is cold-recovered from its checkpoint, and the new
round's role was ignored.

First-launch prompts are unchanged. When an organization round reuses an
instance, or cold-recovers one whose role does not match:
- enable_organization is switched back on. It is never switched off.
- When the round's role differs from the baked one, a constant
  swarm_org_role_override section declares the earlier instruction void.
  The section is removed again when the role matches.
Follow-up reuse only removes the override and otherwise behaves as
before, so no follow-up/round interleaving ends worse than before.

The override text is constant per role and changes only at a round
boundary, so the prompt prefix stays stable between the turns of a round.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/agents/swarm/test_group_org_bootstrap.py`, `tests/agents/swarm/ -k group_org`
- 结果：`-k group_org` 共 236 个通过；改动语句 31/31、分支全覆盖；用真实 SystemPromptBuilder 验证首启 prompt 与 develop 逐字节一致；穷举 follow-up 与组织轮次的交错顺序，没有任何一种比 develop 差。
- 已知遗留：follow-up 复用时，首启烘焙的角色文本仍可能与 follow-up 指令矛盾（与 develop 相同，留给 M06 并发问题一并处理）。原 spike 仍报失败：它要求 prompt 里只出现一种角色文本，而首启 prompt 必须保持不变，所以烘焙文本会一直留着。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![M03 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M03-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

# JiuwenSwarm 缺陷修复：Issue 与 PR 提交手册（给 yuanyujie1993 的 agent）

本手册写给代表 yuanyujie1993 工作的 agent。你的任务是：为下列 8 个已完成的缺陷修复，各提一个 Issue，再提一个关联该 Issue 的 PR。修复代码已经写好，并通过了独立检视，你**不需要也不应该修改修复代码**，除非 rebase 冲突或检视意见要求修改，这时遵守第五节。

本分支（`handoff/issue-pr-guide`）的内容：

| 路径 | 用途 |
|---|---|
| `README.md` | 本手册 |
| `manifest.json` | 每个 bug 的机器可读信息：分支、commit、改动文件、新增用例、Issue 模块、图片链接 |
| `bugs/<ID>/issue-title.txt`、`bugs/<ID>/issue.md` | Issue 标题和正文，正文已经引用了修复前的图片 |
| `bugs/<ID>/pr-title.txt`、`bugs/<ID>/pr.md` | PR 标题和正文（按 `.gitcode/PULL_REQUEST_TEMPLATE.zh-CN.md` 填好），正文已经引用了修复后的图片 |
| `images/<ID>-bug.png`、`images/<ID>-fix.png` | 终端截图。修复前：在 develop 上运行复现脚本和本 PR 新增的回归用例；修复后：在修复分支上运行同样的内容 |

Issue 和 PR 正文中的图片用的是本分支的 raw 链接（`https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/...`），fork 是公开仓库，所以直接引用即可，不需要上传附件。如果目标平台不显示外链图片，再按该平台的方式把 `images/` 下的文件作为附件上传，替换掉正文里的链接。

## 一、总览

| Bug | 分支 | commit | PR 标题 | 改动 |
|---|---|---|---|---|
| M01 | `fix/M01-queued-continuation-cancel` | `1167d7e98` | fix(swarm): keep queued continuations behind the run that owns the session | 2 files, 142 insertions(+), 3 deletions(-) |
| M03 | `fix/M03-reused-instance-role-prompt` | `d47ab9d13` | fix(swarm): supersede the baked role text when a reused instance changes role | 2 files, 567 insertions(+) |
| C11 | `fix/C11-turn-language-detection` | `7d74bc83f` | fix(session): stop the first turn's language detection from locking the session | 5 files, 729 insertions(+), 34 deletions(-) |
| C03 | `fix/C03-cron-rail-write-memory` | `322797e91` | fix(cron): stop CronStorageRail treating write_memory as an external write | 3 files, 73 insertions(+), 1 deletion(-) |
| C06 | `fix/C06-memory-plugin-root` | `d092744d3` | fix(memory): resolve the memory plugin root from the data root | 6 files, 150 insertions(+), 11 deletions(-) |
| M05 | `fix/M05-policy-flags-per-message` | `3d394cd2e` | fix(swarm): reset group policy flags when a new group message is consumed | 4 files, 147 insertions(+), 1 deletion(-) |
| M11 | `fix/M11-acp-chat-stateless` | `ae2b8f130` | fix(tools): declare the acp_chat singleton stateless | 4 files, 143 insertions(+) |
| C10 | `fix/C10-resolve-selection-live-config` | `11353c157` | fix(agent-adapter): resolve personal-edition model selection against live config | 3 files, 103 insertions(+), 1 deletion(-) |

8 个分支都基于同一个 develop（`ff079ac0e`，2026-12-03），改的文件互不重叠，可以按任意顺序提交、各自合入。截至 2026-12-03，上游 develop 已经比这个基线多 38 个提交，所以提 PR 前要先 rebase。

## 二、开始前向 yuanyujie1993 确认（确认不了就停下来问他）

1. **提交平台**：仓库 `AGENTS.md` 要求 PR 面向 `develop`、遵循 `.gitcode/` 模板，模板里的贡献指南链接指向 GitCode（`gitcode.com/openJiuwen`）。GitHub 上的 `openJiuwen-ai/jiuwenswarm` 是 `yuanyujie1993/jiuwenswarm` 的上游（parent）。问清楚 Issue 和 PR 应该提在 GitCode 还是 GitHub。
2. **身份**：只能用 yuanyujie1993 自己的凭据。GitHub 上 `gh auth status` 必须显示 yuanyujie1993；GitCode 用他本人的 token。不要用其他人的凭据。commit 作者已经是 `yuanyujie1993 <yuanyujie@huawei.com>`，rebase 时保持不变，不要加 `Co-Authored-By`，除非他要求。
3. **负责人配置**：检视人、合并人分派以及飞书通知，由根目录的 `CODEREVIEWER`、`COMMITTER`、`USER.json` 配置（格式见 `.claude/rules/ownership-files.md`）。如果 `USER.json` 里没有 yuanyujie1993，提醒他找维护者登记。这 8 个 PR 不修改这三个文件。

## 三、对每个 bug 执行（按 manifest.json 顺序）

```bash
# 0. 准备（只做一次）
git remote add yuan-gh https://github.com/yuanyujie1993/jiuwenswarm.git 2>/dev/null || true
git fetch yuan-gh
git fetch upstream develop                 # upstream = 第二节确认的上游仓库

# 1. 取分支，rebase 到最新 develop，保持单个 commit
git switch -c <branch> yuan-gh/<branch>
git rebase upstream/develop                # 有冲突时按“保持修复语义不变”解决，并记录下来

# 2. 复跑本 PR 新增的回归用例（manifest.json 的 tests 字段），必须全部通过
uv sync && source .venv/bin/activate
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python -m pytest <tests...> -q -p no:cacheprovider --no-cov

# 3. 推到提交平台上 yuanyujie1993 的 fork（rebase 过的分支用 --force-with-lease）
git push -u <fork 远端> <branch>
```

4. **提 Issue**：用缺陷报告模板（`.gitcode/ISSUE_TEMPLATE.zh/001-bug-report.yml`）。
   - 标题：`bugs/<ID>/issue-title.txt`。
   - issue 处理人：“issue 作者自己处理”。
   - 分支 / 模块：`develop`，模块取 manifest 的 `module` 字段。
   - 问题详细描述：`bugs/<ID>/issue.md`。
   - 环境信息：develop 的 commit、Python 3.11+、Linux（个人版）。
   - 版本信息：develop 的 commit。
   - 记下 Issue 编号。
   - GitHub 上可以用：`gh issue create -R <上游> --title "$(cat bugs/<ID>/issue-title.txt)" --body-file bugs/<ID>/issue.md --label bug`。
5. **提 PR**：
   - 目标分支是上游 `develop`，源分支是 fork 上的同名分支。
   - 标题：`bugs/<ID>/pr-title.txt`。
   - 正文：`bugs/<ID>/pr.md`。先把 `Fixes #<Issue 编号>` 替换成第 4 步拿到的编号（只写数字，链接无效）。
   - 如果 rebase 有冲突，在正文的 Test Plan 一节补一句，说明冲突怎么解决的。
   - GitHub 上可以用：`gh pr create -R <上游> --base develop --head yuanyujie1993:<branch> --title "$(cat bugs/<ID>/pr-title.txt)" --body-file <替换了 Issue 编号的 pr.md 副本>`。
   - 平台机器人提示 PR 描述不规范时，改好后评论 `/check-pr`。不知道找谁检视时，可以加 `openjiuwen-assistant` 标签。
6. **出现以下任一情况就停下来，向 yuanyujie1993 报告，不要提交**：
   - 回归用例失败；
   - rebase 冲突改变了修复的逻辑；
   - 上游已经有人修了同一个问题，先搜索已有的 Issue 和 PR。

全部完成后，向 yuanyujie1993 报告：每个 bug 的 Issue 链接、PR 链接、rebase 是否有冲突以及怎么解决的、用例结果。

## 四、图片说明

- `<ID>-bug.png`（红色标题栏）：在 develop 上运行该 bug 的复现脚本，并运行本 PR 新增的回归用例，可以看到 FAIL 和失败的断言。复现脚本是检视时写的，不在仓库里，所以截图是唯一的现场证据；回归用例在 PR 里，维护者可以自己复跑。
- `<ID>-fix.png`（绿色标题栏）：在修复分支上运行同样的内容，全部 OK/passed。
- 例外：M03 的复现脚本有意要求提示词里只出现一种角色文本，而首次启动的提示词必须保持不变，所以修复后它仍会报 FAIL。为此 M03 的修复图只列回归用例，原因写在 PR 的已知遗留里。M05 用的是改过的复现脚本：原版直接改写 `TURN_KEY`，不经过 `on_user_message`；改过的版本走真实的 `on_user_message`。
- 图里的回归用例数可能比 manifest 的函数数多，因为参数化用例按每组参数单独计数。

## 五、需要改代码时（rebase 冲突、检视意见）必须遵守的约束

1. **系统提示词**：只允许不破坏 prefix cache 的改动，也就是内容固定、只在轮次边界变化；不允许每轮动态修改。
2. **不能造成上游死锁或性能下降**：不在事件循环上加阻塞 I/O，不在热路径上加嵌套锁。
3. **不碰有 spec 管辖的模块**：只要文件出现在 `.agents/agent-docs/specs` 某个 spec 的 `files` 列表里，就不能碰，不管 spec 正文是否涉及这块行为。
4. **不改企业版代码**（`jiuwenswarm/enterprise/**`），企业版行为保持不变。
5. **不做需要 Windows 验证的改动，不新增前端按钮或其他 UI 控件。**
6. **一个 bug、一个分支、一个 commit**，只提交和这个 bug 相关的文件。修改后用 `git commit --amend` 和 `git push --force-with-lease`。
7. **测试**：新增 UT 要在 develop 上失败、在修复后通过；改动行和分支的覆盖率保持 100%。
8. **独立检视**：每次返工后，都要再请一个独立的 reviewer agent 做只读检视，给它代码、bug 描述和上面这些约束，不给你自己的结论。检视提出的风险都解决之后才能推送。遇到含义不明确的错误时，不能删除或覆盖用户的有效数据。
9. **检视意见超出本 bug 范围**：回复说明，另开 Issue，不要塞进这个 PR。
10. **仓库规则**：交流使用中文；不运行 ruff、pylint、mypy、prettier 等格式化或静态检查工具；代码注释用英文；用户可见文案要有中英文两版。

关于 B 文档索引：其中 6 个分支带了 B 文档（`.agents/agent-docs/bugfix/...`），但没有改 `INDEX.md`。原因是 `sync_documents.py` 会把 develop 上已经过期的索引整体重排，带进几十行无关改动。rebase 后，如果上游的索引已经是最新的，可以执行 `python .agents/skills/jw-design/scripts/sync_documents.py --document <B 文档路径>`，只保留本条相关的改动；否则保持现状，并在 PR 里说明。

## 六、每个 bug 的详细信息（与 bugs/ 目录下的文件内容一致）


## M01 · fix(swarm): keep queued continuations behind the run that owns the session

- 分支：`fix/M01-queued-continuation-cancel`（GitHub `yuanyujie1993/jiuwenswarm`），commit `1167d7e98`，基于 develop `ff079ac0e`
- 改动：2 files changed, 142 insertions(+), 3 deletions(-)
- 改动文件：`jiuwenswarm/agents/swarm/group_chat.py`, `tests/unit_tests/server/test_group_task_continuation.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 编排与分发`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/server/test_group_task_continuation.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: 取消排队中的续跑会放行其后的续跑，与仍在运行的前序任务并发占用同一私有会话
```

### Issue 正文（`bugs/M01/issue.md`）

> 行号对应 develop `9186c085c`。

#### 现象

同一个专家团队的私有会话 `group-run-<key>` 上排着三个任务：A 正在运行，B 和 C 是依次排队的续跑（`action=continue`）。用户取消 B 后，C 立即开始执行，不再等 A 结束。A 和 C 同时驱动同一个私有团队会话，结果互相干扰：
- C 把会话的 stream task、`_results[team_key]`、`_private_runs[team_key]` 换成了自己的。A 的 leader 调 `complete_team_run` 时，`execution_id` 与 `_private_runs` 中 C 的记录不一致，提交被拒。
- A 结束时 `finally` 弹掉 `_results[team_key]` / `_private_runs[team_key]`，并对共享会话执行 `pause_agent_team`。C 随后无法提交结果（"not awaiting a result"），运行被暂停或判为失败。

#### 触发条件

1. 群聊中的专家团队代理接到一个任务 A，A 完成后对它连续发起两次续跑；或者 A 仍在运行时，又有续跑 B、C 排进同一私有会话。只要 A 还在运行，B 和 C 都会排队（`phase=waiting_for_team`）。
2. 在 A 运行期间，用 `run_team action=cancel execution_id=<B>` 取消 B（`_adjust` 的 waiting 分支）。
3. C 立即启动，与 A 并发。

#### 根因

排队靠“等待前一个 worker”实现：`group_chat.py:721-748` 中 C 的 `after` 是 B 的 worker（`_session_tails[child_session]`），B 的 `after` 才是 A。

取消 B 时（`group_chat.py:855-861`），直接取消 B 的 worker：

```python
if waiting:
    # Not started yet: the private session keeps serving the run ahead of it.
    worker.cancel()
    await asyncio.wait({worker})
```

C 的 `_execute_background`（`group_chat.py:918-927`）只等自己的直接前驱：

```python
if after is not None:
    await asyncio.wait({after})          # B 被取消即返回，A 仍在运行
    async with group_lock(f"group-adjust-{execution['private_team_key']}"):
        manager.register_stream_task(child_session, asyncio.current_task())
        ...
await self._run(key, task, execution=execution, query=query)
```

B 被取消后 `asyncio.wait({B})` 立即返回。C 在锁内既不检查会话上是否还有未结束的 stream task（此时仍是 A），也不改去等 B 的前驱，就覆盖注册并进入 `_run`。`_run`（`:1045`、`:1073`、`:1269-1271`）以 `team_key` 为键写入和清理 `_private_runs` / `_results`，并在结束时暂停共享会话，所以 A 和 C 互相覆盖、互相清理。

代码注释 "the private session keeps serving the run ahead of it" 只考虑了 B 自身，没有考虑排在 B 后面的 C。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![M01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M01-bug.png)


### PR 标题

```text
fix(swarm): keep queued continuations behind the run that owns the session
```

### PR 正文（`bugs/M01/pr.md`）

````markdown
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
````


## M03 · fix(swarm): supersede the baked role text when a reused instance changes role

- 分支：`fix/M03-reused-instance-role-prompt`（GitHub `yuanyujie1993/jiuwenswarm`），commit `d47ab9d13`，基于 develop `ff079ac0e`
- 改动：2 files changed, 567 insertions(+)
- 改动文件：`jiuwenswarm/agents/swarm/group_org_bootstrap.py`, `tests/agents/swarm/test_group_org_bootstrap.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 编排与分发`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/agents/swarm/test_group_org_bootstrap.py tests/agents/swarm/ -k group_org -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: 复用组织实例时首轮烘焙进 leader prompt 的角色文本与 enable_organization 不随角色重置，换 Owner 后指令互相矛盾
```

### Issue 正文（`bugs/M03/issue.md`）

> 行号对应 develop `9186c085c`。

#### 现象

同一个群聊会话里，一个专家团代理的组织实例只在第一次 launch 时创建，之后各轮都复用这个实例。第一次 launch 时，当轮的角色文本会被拼进 `spec.leader.prompt`，成为 leader 的私有 member prompt；`enable_organization` 也在这时写定。复用时只增删了命名 prompt section 和 `complete_team_run` 工具，烘焙进去的文本和开关保持不变。结果如下：
- 上一轮是成员、这一轮是 Owner：leader 同时看到“你不是 Owner，DO NOT REPLY，没有 OPEN 子任务就结束本轮”和“你是 Owner，MANDATORY”两段指令。
- 上一轮是 Owner、这一轮是成员：Owner 指令（“Only then call complete_team_run”）仍在，但 `complete_team_run` 工具已被移除。
- 实例最早由组织结束后的 follow-up 拉起（`enable_organization=False`），下一轮多 @ 时复用为 Owner：`spec.enable_organization` 仍为 False，openjiuwen 的 `ensure_control_tools` / `ensure_team_binding` 直接返回，不挂载 org_* 工具。Owner 无法协调组织，这一轮只能靠 watchdog 或超时收尾。

#### 触发条件

- 场景 A/B：同一会话内连续两轮多 @ 组织（例如 `@insight @business` 后接 `@business @insight`），Owner 按 mention 顺序在两个专家团之间切换（见 `record_organization_plan`，测试 `test_group_org_bootstrap.py:600-634` 中 round-1 的 owner 是 insight、round-2 是 business）。两轮之间实例都在 pool 中存活，且 `current_session_id` 相同。
- 场景 C：组织轮结束后服务重启，或实例被逐出 pool。用户随后单 @ 该专家团，`saved_organization_instance` 读到落盘记录后走 `run_instance_followup`，此时以 `enable_organization=False` 和 `_FOLLOWUP_PROMPT_SUFFIX` 新 launch 实例。之后同一会话再发起多 @ 组织，该实例被选为 Owner（或成员）。

#### 根因

首次 launch 时，角色被写进 spec（`jiuwenswarm/agents/harness/team/expert_org/launcher.py:1122-1139`）：

```python
if enable_organization is not None and "enable_organization" in type(spec).model_fields:
    spec.enable_organization = enable_organization
...
if leader_prompt_suffix:
    spec.leader = spec.leader.model_copy(update={"prompt": (spec.leader.prompt or "") + "\n" + leader_prompt_suffix})
```

`spec.leader.prompt` 经 `TeamBackend(leader_prompt=...)` 和 `spawn_member(prompt=...)` 成为 leader 的私有 member prompt（`member_prompt.md` / 成员行），随实例一直存在。suffix 的取值见 `group_org_bootstrap.py:1632-1645`：Owner 用 `_OWNER_PROMPT_SUFFIX`，成员用 `_MEMBER_SILENCE`，follow-up 用 `_FOLLOWUP_PROMPT_SUFFIX`。

复用路径 `jiuwenswarm/agents/swarm/group_org_bootstrap.py:1609-1618` 直接返回，只调用 `_sync_reused_member_role`（:1657-1707）：

```python
remove_tool("complete_team_run")
builder.remove_section("swarm_org_owner")
builder.remove_section("swarm_instance_followup")
if not is_owner:
    return
add_tool(CompleteTeamRun(...)); builder.add_section(PromptSection(name="swarm_org_owner", ...))
```

`_set_member_instance_silence`（:1400-1430）也只增删 `swarm_org_member_silence` section。这些函数都不会改 `spec.leader.prompt` 中已烘焙的文本，也不会改 `spec.enable_organization`。复用路径随后调用 `install_organization_lifecycle`，但 openjiuwen `organization/runtime.py:518` 和 `:1394` 看到 `enable_organization=False` 就直接返回，组织控制工具和绑定都不会挂上。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![M03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M03-bug.png)


### PR 标题

```text
fix(swarm): supersede the baked role text when a reused instance changes role
```

### PR 正文（`bugs/M03/pr.md`）

````markdown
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
````


## C11 · fix(session): stop the first turn's language detection from locking the session

- 分支：`fix/C11-turn-language-detection`（GitHub `yuanyujie1993/jiuwenswarm`），commit `7d74bc83f`，基于 develop `ff079ac0e`
- 改动：5 files changed, 729 insertions(+), 34 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/enterprise/config/B_20261201_2100_turn-language-follows-query.md`, `jiuwenswarm/common/i18n/translate.py`, `jiuwenswarm/server/runtime/agent_adapter/interface.py`, `tests/unit_tests/agentserver/test_request_language_context.py`, `tests/unit_tests/common/test_i18n_translate.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 单Agent模式`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/common/test_i18n_translate.py tests/unit_tests/agentserver/test_request_language_context.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: 首轮 query 语言检测（CJK<25% 判 en）把整个会话的框架语言锁死，中文用户首条消息带代码/报错即全程英文，个人版同样生效
```

### Issue 正文（`bugs/C11/issue.md`）

> 行号对应 develop `9186c085c`。

#### 现象

中文用户（个人版 `preferred_language: zh`，或企业版偏好为 zh）在新会话的第一条消息里贴了一段英文报错、文件路径或命令，例如“帮我看下这个报错：TypeError: Cannot read properties of undefined ... at ChatPanel.tsx”。这条消息被判为 `en`，并写入 `session_metadata.session_language`。此后即使用户发的全是中文，这个会话的引导句（lead-in）、框架文案、团队 rails/工具描述/persona 都保持英文。模型正文仍按 `match` 跟随用户的语言，结果就是“中文提问 → 英文框架文案 + 中文回答”混排，正是 #7491 想修掉的那类现象，只是中英方向反过来了。要恢复只能新开会话。

#### 触发条件

1. 任意版本形态。个人版同样触发：B 文档第 7 条写的是“个人版仍以 yaml 为准，‘跟随 query’不在其生效范围”，但实际上 `resolve_turn_language` 在个人版也会做 query 检测，见下面的根因。
2. 新会话的第一条 chat 消息中，基本区 CJK 字符占“CJK + ASCII 字母”总数不到 25%。典型例子：一句中文加上英文报错、路径、命令或代码；或者只发了 `hi`、`ok`。
3. 之后的回合不管用什么语言，`_resolve_session_language` 都返回第一次存下的值。

#### 根因

1. `jiuwenswarm/common/i18n/translate.py:153-181` `detect_query_language`：直接统计原文里 CJK 字符与 ASCII 字母的比例，不剥离代码块、URL、路径、报错堆栈，低于 25% 就判为 `en`：
   ```python
   if cjk / total >= 0.25:
       return "zh"
   return "en"
   ```
2. `jiuwenswarm/enterprise/config/preferred_language.py:172-201` `resolve_turn_language`：只要检测结果不是 None，就优先采用检测值，偏好链只在检测不出时兜底。`bind_preferred_language`（:204-212）在个人版只是 `yield _yaml_or_en()`，没有其它分叉，所以个人版的 yaml `zh` 也会被检测值覆盖。
3. `jiuwenswarm/server/runtime/agent_adapter/interface.py:426-455` `_resolve_session_language`：metadata 里有存值就直接返回存值，本轮的检测结果被忽略。`session_history.py:1860` 每次记录接纳时都把 `session_turn_language()`（也就是会话语言）写回 metadata，首轮的值因此一直保留。
4. 单 agent 的 `_build_inputs`（`interface.py:2229-2260`）把 `conversation_language` 作为 `RequestContext.turn_language`，由它决定 `UserTurn.language`，进而决定 lead-in（`user_turn.py:525`）和框架文案。团队路径按它建队，在建队时固化文案。

单独看，每一项都是 B 文档（`.agents/agent-docs/bugfix/jiuwenswarm/enterprise/config/B_20261201_2100_turn-language-follows-query.md`）记录过的取舍：25% 阈值、不剥离代码块、会话级固化。但把“对单条样本做粗糙检测”和“永久固化”叠在一起，一次误判的影响就扩大到整个会话；同时偏好链只在检测不出时兜底，已配置的偏好在第一轮也会被覆盖。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![C11 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C11-bug.png)


### PR 标题

```text
fix(session): stop the first turn's language detection from locking the session
```

### PR 正文（`bugs/C11/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

A Chinese user whose first message carried an English traceback, code or
error text was detected as English (CJK share below 25%) and the whole
single-agent session kept English framework text, in the personal edition
as well.

- Single-agent turns now follow each turn's own detected language and fall
  back to the session language, then the preference, only when a turn is
  inconclusive.
- Detection is promote-only: the original ratio rule runs first and its
  zh / None results are returned unchanged. Only an "en" result is
  re-checked on the first 8000 characters with line-structured blocks
  (closed code fences, Python traceback / File lines, JS/Java frame lines,
  error tails at line start or glued to CJK) removed; it becomes "zh" when
  the remaining prose is at least 50% CJK. No turn can be demoted relative
  to the previous detector.
- All patterns are anchored at line starts or CJK boundaries and use
  possessive quantifiers, so stripping stays linear (worst ~2 ms on an
  8000-character head).

The system prompt, tools and rails are not affected by the per-turn
language; it only reaches the user-turn lead-in.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/common/test_i18n_translate.py`, `tests/unit_tests/agentserver/test_request_language_context.py`
- 结果：定向 218 个通过；语言相关 9 个文件 844 通过、2 跳过；经过 `_build_inputs` 的 17 个文件 615 通过；改动行 33/33、分支 18/18 覆盖；6000 条随机输入的属性测试证明“只升不降”（任何输入都不会比 develop 判得更差）；回溯最坏情况 8K 输入约 2ms（develop 0.8ms）。
- 已知遗留：英文很短、带中文名并另起一行贴代码/堆栈的消息（如 `Fix 登录页` + traceback）可能判为 zh；团队会话仍固定首轮语言；CRLF 的 JS 栈帧不剥离。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![C11 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C11-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档
````


## C03 · fix(cron): stop CronStorageRail treating write_memory as an external write

- 分支：`fix/C03-cron-rail-write-memory`（GitHub `yuanyujie1993/jiuwenswarm`），commit `322797e91`，基于 develop `ff079ac0e`
- 改动：3 files changed, 73 insertions(+), 1 deletion(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/agents/harness/common/rails/B_20261203_2244_cron-rail-write-memory.md`, `jiuwenswarm/agents/harness/common/rails/cron_storage_rail.py`, `tests/unit_tests/agentserver/test_cron_storage_rail.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 定时`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/agentserver/test_cron_storage_rail.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: CronStorageRail 前缀匹配把 write_memory 误判为外部写工具，沙箱模式下定时任务无法写记忆
```

### Issue 正文（`bugs/C03/issue.md`）

> 行号对应 develop `9186c085c`。

#### 现象

定时任务（cron）会话只要不是 LOCAL 模式，模型调用 `write_memory` 都会被拦截，返回
`Cron execution sessions require a protected sandbox for this tool.`。沙箱已按要求把 cron 目录只读挂载时也一样。
同族的 `edit_memory`、`read_memory` 不受影响，所以定时任务能读记忆、能改已有条目，却不能新写。

#### 触发条件

1. Agent 以 SANDBOX 模式运行（jiuwenbox），或 sysop card 为 None。
2. 会话是定时任务执行会话（`_is_cron_execution_session` 为真）。
3. 记忆启用，模型调用 `write_memory`。DeepAgent 默认注册该工具，见 `openjiuwen/harness/deep_agent.py:260`，以及 `interface_deep.py:15382-15391` 的恢复逻辑。

#### 根因

`jiuwenswarm/agents/harness/common/rails/cron_storage_rail.py:23-30`（develop HEAD）：

```python
_EXTERNAL_TOOLS = frozenset({
    "write_text_file", "create_terminal", "apply_patch", "extract_archive",
    "write", "search_replace",
})

def _matches_tool(name: str, tools: frozenset[str]) -> bool:
    return any(name == tool or name.startswith(tool + "_") for tool in tools)
```

前缀匹配本来是为了覆盖带后缀的变体，比如 `bash_xxx`。但 `_EXTERNAL_TOOLS` 里有通用词 `"write"`，于是所有 `write_*` 工具都被当成“客户端外部写”。
`before_tool_call`（:75-88）对外部工具只放行 LOCAL 模式，不看沙箱是否已保护 cron 目录，所以 `write_memory` 在非 LOCAL 模式下一律被拒。
`write_memory` 写的是记忆目录，不碰 Gateway cron 存储，不应该被这道闸拦下。

同一套匹配还有类似的隐患，目前未构成实际问题：`code` 会匹配 `code_agent` 这类名称，`shell` 会匹配任何 `shell_*`。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![C03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C03-bug.png)


### PR 标题

```text
fix(cron): stop CronStorageRail treating write_memory as an external write
```

### PR 正文（`bugs/C03/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

The rail matches external client-write tools by prefix, and its list
contains the generic name "write", so the agent's own write_memory tool
was classified as an external write and rejected in every non-LOCAL cron
session. Memory could not be written from scheduled tasks in sandbox mode.

write_memory is the SDK WriteMemoryTool: it is limited to a single file
name inside the memory directory and writes through the session's
SysOperation, like edit_memory, which the rail already allows. Exempt
that exact name; every other tool name, including write, write_text_file
and other write_* tools, is classified exactly as before.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/agentserver/test_cron_storage_rail.py`
- 结果：27 个通过（develop 上新增的 4 个 `write_memory` 用例失败）；相关 90 个通过；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：memory 目录中若预先存在指向 cron 文件的符号链接，写入会跟随链接；develop 上的 `edit_memory` 本来就有同样问题，需要在 SDK 写入前校验真实路径，属于另一个问题。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![C03 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C03-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档
````


## C06 · fix(memory): resolve the memory plugin root from the data root

- 分支：`fix/C06-memory-plugin-root`（GitHub `yuanyujie1993/jiuwenswarm`），commit `d092744d3`，基于 develop `ff079ac0e`
- 改动：6 files changed, 150 insertions(+), 11 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/agents/harness/common/memory/B_20261203_2245_memory-plugin-root-data-dir.md`, `docs/en/Memory.md`, `"docs/zh/\350\256\260\345\277\206.md"`, `jiuwenswarm/agents/harness/common/memory/external_memory_builder.py`, `jiuwenswarm/agents/harness/common/memory/plugin_discovery.py`, `tests/unit_tests/agentserver/memory/test_plugin_discovery.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 记忆`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/agentserver/memory/ -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: 自定义记忆插件目录写死 Path.home()/.jiuwenswarm，忽略 JIUWENSWARM_DATA_DIR / JIUWENSWARM_HOME
```

### Issue 正文（`bugs/C06/issue.md`）

> 行号对应 develop `9186c085c`。

#### 现象

如果设置了 `JIUWENSWARM_DATA_DIR`（多实例 / ADX 部署）或 `JIUWENSWARM_HOME`，`memory.external.provider: <插件名>` 仍然只到当前系统用户的 `~/.jiuwenswarm/plugins/memory/<name>/` 下找插件。插件放在实例数据根下会找不到：日志只有一条 warning `plugin '<name>' entry not found`，外部记忆被静默关闭。同一台机器上的多个实例还会共用、互相加载同一份插件代码，破坏实例隔离。

#### 触发条件

1. 设置 `JIUWENSWARM_DATA_DIR=/path/to/instance`（`deploy/adx/gateway_handler.sh:246,320,521` 就是这样启动实例的），或设置 `JIUWENSWARM_HOME`。
2. 按“数据根下 `plugins/memory/<name>/plugin.py`”的约定安装插件，并配置 `memory.external.provider: <name>`。
3. 启动会话，`build_external_memory_rail` → `_load_plugin_provider` → `load_memory_plugin` 去 `Path.home()/.jiuwenswarm/plugins/memory` 下找，结果找不到；或者加载到另一个实例的插件。

#### 根因

`jiuwenswarm/agents/harness/common/memory/plugin_discovery.py:19`（develop HEAD）：

```python
PLUGIN_ROOT = Path.home() / ".jiuwenswarm" / "plugins" / "memory"
```

这个路径在 import 时固定，直接用的是 `Path.home()`，没有走数据根取值函数 `jiuwenswarm/common/paths.py:292` `get_user_workspace_dir()`。该函数的优先级是：`JIUWENSWARM_DATA_DIR` → `get_user_home()`（`JIUWENSWARM_HOME` → `Path.home()`）/ `.jiuwenswarm`。生产调用方 `external_memory_builder.py:60-65` → `:487-506` `_load_plugin_provider` 不传 `plugin_root`，所以总是落到这个写死的路径。仓库 AGENTS.md 规定“新增路径一律走这些函数”，这里违反了该约定。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![C06 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C06-bug.png)


### PR 标题

```text
fix(memory): resolve the memory plugin root from the data root
```

### PR 正文（`bugs/C06/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

plugin_discovery fixed the plugin directory at import time as
Path.home()/.jiuwenswarm/plugins/memory, so with JIUWENSWARM_DATA_DIR or
JIUWENSWARM_HOME set, plugins installed under the data root were never
found and external memory was silently disabled, while instances on the
same machine all loaded the home-directory plugins.

Resolve it on each call as get_user_workspace_dir()/plugins/memory.
Plugins are machine-installed code, so they stay at the data root, not
under profile/. With no environment variables the path is unchanged.
PLUGIN_ROOT remains available as a read-only compatibility attribute.
The zh/en memory docs describe the resolved location.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/agentserver/memory/`
- 结果：设置 `JIUWENSWARM_DATA_DIR` 与只设置 `JIUWENSWARM_HOME` 两种环境下，均为 367 通过、5 跳过；新用例在 develop 上 5 个失败；改动行与分支覆盖 100%；spike 三种场景通过。
- 已知遗留：`PLUGIN_ROOT` 改为只读兼容属性，给它赋值不再能重定向插件目录（仓库内没有这种用法）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![C06 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C06-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [x] **文档**：已同步 docs/zh 与 docs/en 中的说明
````


## M05 · fix(swarm): reset group policy flags when a new group message is consumed

- 分支：`fix/M05-policy-flags-per-message`（GitHub `yuanyujie1993/jiuwenswarm`），commit `3d394cd2e`，基于 develop `ff079ac0e`
- 改动：4 files changed, 147 insertions(+), 1 deletion(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/agents/swarm/B_20261203_2247_policy-flags-per-message.md`, `jiuwenswarm/agents/swarm/group_execution.py`, `tests/agents/swarm/test_group_route.py`, `tests/agents/swarm/test_group_turn.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 编排与分发`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/agents/swarm/test_group_turn.py tests/agents/swarm/test_group_route.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: GroupTaskPolicyRail 的 _delegated / _organization_decision 只在 invocation 开始时重置，同一 invocation 内后续群消息继承上一条的标志
```

### Issue 正文（`bugs/M05/issue.md`）

> 行号对应 develop `9186c085c`。

#### 现象

一个群聊成员在同一次 invocation 里处理多条群消息（排队的 follow-up 批次、steering 插入的新消息，或 `bind_consumed_group_turn` 主动拆出的多条组织消息）时，前一条消息留下的标志会作用到后一条：
- **`_delegated`**：专家团代理对消息 1 调用 `run_team` 并被接受。同一 invocation 里又消费了消息 2（例如一个与任务无关的简单问题），代理用 `group_send_message` 回答时被拒，模型看到的错误是 “Your expert team is working on this request … Do not post an acknowledgement. End your turn.”。消息 2 得不到回复。
- **`_organization_decision`**：Owner 已用 `group_send_message` / `run_team` / `ask_user` 决定了多团队消息 “one”，随后在同一 invocation 里接手多团队消息 “two”，用纯文本回答。`_deliver_pending_owner_answer` 因标志已置位直接返回，回答没有发出。invocation 结束时 `after_invoke` 把 “two” 的路由标为 `failed`（`owner_turn_ended_without_reply`）。

#### 触发条件

- 群聊（`conversation_mode == "group_chat"`）中，同一成员在一次 invocation 内消费了两条及以上的群消息。openjiuwen 对每条 steering / follow-up 输入都会触发 `ON_USER_MESSAGE`，但不会再次触发 `BEFORE_INVOKE`（`openjiuwen/core/single_agent/rail/base.py:637-640`）。
- 多条组织消息同批到达时，`bind_consumed_group_turn`（`group_turn.py:295-302`）会主动把后续消息放回 steering 队列，让它们在**同一 invocation** 中依次处理。所以第二种情形是设计内的常规路径，不只是边角情况。
- 第一条消息里成功调用了 `run_team`（被接受且未直接发群），或者成功调用了 `group_send_message` / `ask_user` / `run_team`。

#### 根因

`jiuwenswarm/agents/swarm/group_execution.py`（develop HEAD）：

两个标志只在 `before_invoke` 重置（:428-431）：
```python
async def before_invoke(self, ctx):
    ...
    self._delegated = False
    self._organization_decision = False
```

`after_tool_call` 置位（:670-682）：
```python
if success is True:
    self._organization_decision = True
...
if isinstance(data, dict) and data.get("accepted") and not data.get("posted_to_group"):
    self._delegated = True
```

读取方按“当前消息”的语义使用它们：
- `before_tool_call` :566-572：`_delegated` 为真且 `group_send_message` 不带 `execution_id` 时拒绝。
- `_deliver_pending_owner_answer` :400-401：`_organization_decision` 为真时不投递。docstring 写的是 “a … decision already made **in the turn**”。

切换到下一条消息的入口是 `on_user_message` → `bind_consumed_group_turn`（:291-309、`group_turn.py:248-318`）。这里只改写 `ctx.extra[TURN_KEY]`，不重置这两个标志。两个标志实际是 invocation 级，语义上却应是消息（turn）级。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![M05 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M05-bug.png)


### PR 标题

```text
fix(swarm): reset group policy flags when a new group message is consumed
```

### PR 正文（`bugs/M05/pr.md`）

````markdown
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
````


## M11 · fix(tools): declare the acp_chat singleton stateless

- 分支：`fix/M11-acp-chat-stateless`（GitHub `yuanyujie1993/jiuwenswarm`），commit `ae2b8f130`，基于 develop `ff079ac0e`
- 改动：4 files changed, 143 insertions(+)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/agents/harness/common/tools/B_20261203_2250_acp-chat-shared-stateless.md`, `jiuwenswarm/agents/harness/common/tools/acp_chat/tool.py`, `tests/agents/swarm/test_swarm_assembly.py`, `tests/unit_tests/agentserver/test_code_adapter_acp_chat_tool.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 Agent Core harness`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/agentserver/test_code_adapter_acp_chat_tool.py tests/agents/swarm/test_swarm_assembly.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: code_extra_tools 返回的 acp_chat 单例未标记 stateless，多成员共享 card id 被改写，一个成员收尾后其它成员的 acp_chat 失效
```

### Issue 正文（`bugs/M11/issue.md`）

> 行号对应 develop `9186c085c`。

#### 现象

配置了 `acp_agents` 的 code 模式团队里，多个成员共用同一个 `acp_chat` 模块级单例。后注册的成员会把共享 card 的 id 改成自己的 `acp_chat_<owner>`。只要这个成员先收尾（`teardown_tools`），其它仍在运行的成员再调用 `acp_chat` 就会报 `Tool instance not found in resource_mgr: acp_chat_<另一个成员>`。

#### 触发条件

1. `config.yaml` 配置了至少一个 `acp_agents.<name>`，使 `swarm.code_extra_tools` 的 `acp_enabled=True`（`config_specs.py:611`）。
2. 使用 code profile 的团队（`_CODE_TOOL_NAMES` 含 `CODE_EXTRA_TOOLS`，`config_specs.py:183-199`），同一进程中有 ≥2 名成员。
3. 成员 B 在成员 A 之后建好（B 改写了共享 card id），B 先结束本轮并执行 `AbilityManager.teardown_tools()`。
4. A 之后调用 `acp_chat`，查不到工具实例。

#### 根因

`jiuwenswarm/agents/swarm/providers/tools.py:653-664`（develop HEAD）：

```python
def build_code_extra_tools(params, ctx):
    ...
    try:
        from jiuwenswarm.agents.harness.common.tools.acp_chat import acp_chat
        return [acp_chat]          # 未经 _mark_stateless
```

`acp_chat` 是 `@tool` 装饰出的模块级单例（`agents/harness/common/tools/acp_chat/tool.py:94`），同文件其它单例（`generate_image`、`video_understanding`、`generate_video`、小艺手机工具等，:418-477）都经过 `_mark_stateless`，唯独这里没有。`card.stateless` 默认 False，openjiuwen `AbilityManager.add_ability` 会把它当成成员私有工具：

- 改写 `card.id = f"{card.name}_{owner_id}"`，并以 `refresh=True` 按新 id 注册。由于所有成员共享同一个 card 对象，最后一个注册的成员覆盖了所有成员看到的 id。
- `teardown_tools` 按 `card.id == f"{name}_{owner_id}"` 精确删除。持有当前 id 的成员收尾时，会删掉其它成员执行时要查找的那个 id（`ability_manager.py:2062` 按 `card.id` 从 `resource_mgr` 取实例）。

`_mark_stateless` 的 docstring 写的正是这种后果：“Without this flag the harness would treat them as agent-owned and rewrite the shared card id per member, corrupting it.”

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![M11 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M11-bug.png)


### PR 标题

```text
fix(tools): declare the acp_chat singleton stateless
```

### PR 正文（`bugs/M11/pr.md`）

````markdown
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
````


## C10 · fix(agent-adapter): resolve personal-edition model selection against live config

- 分支：`fix/C10-resolve-selection-live-config`（GitHub `yuanyujie1993/jiuwenswarm`），commit `11353c157`，基于 develop `ff079ac0e`
- 改动：3 files changed, 103 insertions(+), 1 deletion(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/server/runtime/agent_adapter/B_20261203_2259_resolve-selection-live-config.md`, `jiuwenswarm/server/runtime/agent_adapter/model_factory.py`, `tests/unit_tests/test_model_resource_fixes.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 单Agent模式`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/test_model_resource_fixes.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: resolve_selection 改用 configure() 时的配置快照解析模型，改模型/新增模型后在未重跑 configure 的 adapter 上解析到旧配置或报 unknown model_id
```

### Issue 正文（`bugs/C10/issue.md`）

> 行号对应 develop `9186c085c`。

#### 现象

`_resolve_stable_model` 的契约是“按解析后的内容缓存，编辑无需重启即生效”（`interface_deep.py:8689`）。本提交之后，`ModelFactory.resolve_selection` 在调用方不传 catalog 时，用的是最近一次 `configure()` 存下来的 `self.configuration` 快照，而不是当前的 `config.yaml`。只要某个 adapter 上还没有重跑 `configure()`：
- 修改了已有模型（api_base、api_key、model_name 等）之后，请求仍按旧参数构建客户端。
- 新增一个模型并在会话里选中之后，`_requested_model_name` 用实时的 `ModelCatalog()` 得到 `model:<新 id>`，`resolve_selection` 却拿旧快照去校验，抛出 `ModelSelectionError: unknown model_id`，这一轮对话失败。

个人版和企业版都受影响。企业版是本提交的目标场景，快照里存的是 Manager 模板，问题相同。

#### 触发条件

1. adapter 启动或上一次 reload 时执行过 `_create_model()` → `ModelFactory.configure(config)`，`model_factory.py:281` 把当时的 config 存进 `self.configuration`。
2. 之后 `get_config()` 的内容变了，但这个 adapter 还没有再走 `_create_model()`。已知会出现这种情况的路径：
   - root adapter 还没有构建 DeepAgent 实例时，reload 走 `interface_deep.py:13911-13935` 分支：只刷新 `_config_base_cache` 并级联给 session adapter，不调用 `_create_model`，factory 快照不会更新。
   - session adapter 的 reload 是懒执行的（`_mark_session_adapters_stale_for_reload`，在请求边界才执行，见 `interface_deep.py:4243-4300`），并且有多个提前返回的分支：smart permission lifecycle 下非 Host 外部输入（审批续跑、内部派发）、失败后的重试抑制、权限 reload 被推迟。走到这些分支时，模型快照不会更新。
   - 配置写回和 reload RPC 之间的窗口期，以及绕过 Web UI、直接编辑 `config.yaml` 的情况。
3. 在这个 adapter 上发起请求：走 `_resolve_stable_model` → `resolve_selection(catalog=None)`。

#### 根因

`jiuwenswarm/server/runtime/agent_adapter/model_factory.py:110-121`（develop HEAD，由本提交引入）：

```python
if catalog is None and isinstance(self.configuration, dict) and self.configuration:
    from jiuwenswarm.common.model_catalog import ModelCatalog
    catalog = ModelCatalog(self.configuration)      # configure() 时的快照
resolver = ModelSelectionResolver(catalog) if catalog is not None else ModelSelectionResolver()
```

本提交之前，`catalog=None` 时走 `ModelSelectionResolver()` → `ModelCatalog()` → `get_config()`，每次请求读取的都是实时配置。现在只要 `configure()` 跑过一次（每个正常的 adapter 都会跑），就固定使用快照。同时，上游 `_requested_model_name`（`interface_deep.py:8598`，其中 :8640、:8660 两处 `ModelCatalog()`）仍然用实时配置来决定 `requested`。两边的数据来源不一致，于是出现“上游认为存在，下游报 unknown”。

现有测试 `tests/unit_tests/test_model_resource_fixes.py::test_hot_edit_recompiles_same_selection` 用的是裸 adapter（没有调用过 `configure()`，`configuration` 为空），所以不会走到这个分支，没有发现回归。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![C10 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C10-bug.png)


### PR 标题

```text
fix(agent-adapter): resolve personal-edition model selection against live config
```

### PR 正文（`bugs/C10/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Commit 5dea077c9 made ModelFactory.resolve_selection fall back to the
configure() snapshot whenever no catalog is passed, so that enterprise
Manager template ids resolve. Every adapter runs configure(), so the
personal edition also switched to the snapshot, while the upstream
_requested_model_name still reads the live ModelCatalog(). After a model
edit (api_base, a newly added model) the adapter resolved stale settings
or failed with unknown model_id until it was configured again.

Use the snapshot only when is_enterprise(); the enterprise condition is
otherwise unchanged. The personal edition reads the live, cached config
again, as before 5dea077c9. Callers that pass a catalog are unaffected.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/test_model_resource_fixes.py`
- 结果：71 个通过；相关 28 个文件 652 通过、1 跳过；企业版模型相关 55 通过；回归用例在 develop 上失败；改动行与分支覆盖 100%；个人版 spike 通过。
- 已知遗留：企业版仍按 `configure()` 快照解析：Manager 模板改动后，没有重新 configure 的 adapter 继续用旧模板（按约束未改企业版行为）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![C10 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C10-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档
````

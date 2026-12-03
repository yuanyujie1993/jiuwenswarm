# JiuwenSwarm 缺陷修复：Issue 与 PR 提交手册（给 yuanyujie1993 的 agent）

本手册写给代表 yuanyujie1993 工作的 agent。你的任务是：为下列 21 个已完成的缺陷修复，各提一个 Issue，再提一个关联该 Issue 的 PR。修复代码已经写好，并通过了独立检视，你**不需要也不应该修改修复代码**，除非 rebase 冲突或检视意见要求修改，这时遵守第五节。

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
| C03 | `fix/C03-cron-rail-write-memory` | `322797e91` | fix(cron): stop CronStorageRail treating write_memory as an external write | 3 files, 73 insertions(+), 1 deletion(-) |
| C06 | `fix/C06-memory-plugin-root` | `d092744d3` | fix(memory): resolve the memory plugin root from the data root | 6 files, 150 insertions(+), 11 deletions(-) |
| M05 | `fix/M05-policy-flags-per-message` | `3d394cd2e` | fix(swarm): reset group policy flags when a new group message is consumed | 4 files, 147 insertions(+), 1 deletion(-) |
| M11 | `fix/M11-acp-chat-stateless` | `ae2b8f130` | fix(tools): declare the acp_chat singleton stateless | 4 files, 143 insertions(+) |
| C10 | `fix/C10-resolve-selection-live-config` | `11353c157` | fix(agent-adapter): resolve personal-edition model selection against live config | 3 files, 103 insertions(+), 1 deletion(-) |
| N1-01 | `fix/N1-01-expert-batch-metadata-off-loop` | `f234fd74a` | fix(runtime): move expert batch session metadata I/O off the event loop | 3 files, 306 insertions(+), 17 deletions(-) |
| N2-01 | `fix/N2-01-diff-ignore-blank-line-numbers` | `7c7b18179` | fix(tools): report original line numbers in diff_files when ignoring blank lines | 3 files, 258 insertions(+), 13 deletions(-) |
| N2-02 | `fix/N2-02-user-todos-separator-data-loss` | `87b7ad2fe` | fix(tools): keep user todo descriptions with separator lines intact | 3 files, 205 insertions(+), 12 deletions(-) |
| N2-04 | `fix/N2-04-spreadsheet-truncation-rows` | `0fb0db6a9` | fix(tools): keep read_spreadsheet row range and paging hint when truncating | 3 files, 404 insertions(+), 32 deletions(-) |
| N3-01 | `fix/N3-01-stream-close-full-buffer-lane` | `f1604c9a3` | fix(runtime): release stream producer when consumer leaves a full buffer | 3 files, 298 insertions(+), 2 deletions(-) |
| N3-03 | `fix/N3-03-symphony-snapshot-off-loop` | `82ff853e2` | fix(symphony): hash skillpack evidence members off the event loop | 3 files, 136 insertions(+), 9 deletions(-) |
| N3-04 | `fix/N3-04-skillpack-offer-card-i18n` | `10848dcb8` | fix(symphony): localize the skillpack offer confirmation card | 5 files, 213 insertions(+), 16 deletions(-) |
| N4-01 | `fix/N4-01-rea-install-single-runner` | `03c047255` | fix(rea): start a single runner for concurrent install requests | 3 files, 247 insertions(+), 2 deletions(-) |
| N4-03 | `fix/N4-03-auto-harness-token-file-mode` | `0a67318e6` | fix(config): store auto-harness config with owner-only permissions | 3 files, 153 insertions(+) |
| N4-04 | `fix/N4-04-config-sync-failure-reload` | `fef08958e` | fix(config): reload committed YAML switches when TUI models sync fails | 3 files, 168 insertions(+), 27 deletions(-) |
| N5-01 | `fix/N5-01-proxy-delete-clears-route-state` | `6f9861e92` | fix(jiuwenbox): clear enabled prefix and state when deleting a proxy route | 3 files, 218 insertions(+), 1 deletion(-) |
| N5-02 | `fix/N5-02-proxy-readd-after-last-delete` | `29682da5f` | fix(jiuwenbox): keep global proxy after deleting the last route | 3 files, 248 insertions(+), 5 deletions(-) |
| N5-03 | `fix/N5-03-lite-cidr-allowlist` | `28a683d28` | fix(jiuwenbox): reject CIDR ranges and keep public IPv6 hosts in Lite egress allow-list | 5 files, 218 insertions(+), 7 deletions(-) |
| N5-04 | `fix/N5-04-proxy-update-keeps-routes-enabled` | `f04341b7a` | fix(jiuwenbox): keep running proxy routes enabled after route update | 3 files, 195 insertions(+) |

分支分两批，基线不同：

- **第一批 7 个**（M01、M03、C03、C06、M05、M11、C10）基于 develop `ff079ac0e`。上游 develop 已经比它多 38 个提交，提 PR 前要先 rebase。
- **第二批 14 个**（N 开头）基于 develop `96e734d91`，即 2026-12-03 上游 develop 的 head，也是 fork 现在的 develop。上游 develop 没有新提交时，可以直接提 PR；有新提交就同样先 rebase。

每个分支都可以单独合入，顺序任意。改同一文件的几组分支，已经验证过合在一起没有冲突、测试全部通过：

- N5-01、N5-02、N5-04 都改 `jiuwenbox/src/jiuwenbox/proxy/inference_privacy_proxy_manager.py`。三者合并后，三个复现脚本都通过，随机生命周期测试 0 违规。
- N4-03、N4-04 都改 `jiuwenswarm/common/config_panel/tui_models_handlers.py`。
- N3-03、N3-04 都改 `jiuwenswarm/runtime/symphony/service.py`。
- 第二批 14 个分支一起合到 `96e734d91` 上没有冲突，各分支新增的测试全部通过。

后合入的 PR 如果和先合入的发生文本冲突，rebase 后保留双方的改动即可。

> **暂缓：N5-02、N5-04。** 这两个分支正在按检视意见返工：update 不再重启监听，同时统一关停语义。本分支会在它们复检通过后更新 commit、截图和正文。在本手册的这两行改成新 commit 之前，先不要为它们提 Issue 和 PR；其余 19 个可以照常提交。

## 二、开始前向 yuanyujie1993 确认（确认不了就停下来问他）

1. **提交平台**：仓库 `AGENTS.md` 要求 PR 面向 `develop`、遵循 `.gitcode/` 模板，模板里的贡献指南链接指向 GitCode（`gitcode.com/openJiuwen`）。GitHub 上的 `openJiuwen-ai/jiuwenswarm` 是 `yuanyujie1993/jiuwenswarm` 的上游（parent）。问清楚 Issue 和 PR 应该提在 GitCode 还是 GitHub。
2. **身份**：只能用 yuanyujie1993 自己的凭据。GitHub 上 `gh auth status` 必须显示 yuanyujie1993；GitCode 用他本人的 token。不要用其他人的凭据。commit 作者已经是 `yuanyujie1993 <yuanyujie@huawei.com>`，rebase 时保持不变，不要加 `Co-Authored-By`，除非他要求。
3. **负责人配置**：检视人、合并人分派以及飞书通知，由根目录的 `CODEREVIEWER`、`COMMITTER`、`USER.json` 配置（格式见 `.claude/rules/ownership-files.md`）。如果 `USER.json` 里没有 yuanyujie1993，提醒他找维护者登记。这些 PR 都不修改这三个文件。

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
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python -m pytest <tests...>
# N5 开头的 jiuwenbox 分支：PYTHONPATH=jiuwenbox/src:. （venv 里另装了一份 jiuwenbox，源码路径要放在前面） -q -p no:cacheprovider --no-cov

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
- 例外：M03 的复现脚本有意要求提示词里只出现一种角色文本，而首次启动的提示词必须保持不变，所以修复后它仍会报 FAIL。为此 M03 的修复图只列回归用例，原因写在 PR 的已知遗留里。N3-03 也一样：证据记录的那次小写入有意留在事件循环上，复现脚本里 `record_trace` 一行仍报 FAIL，修复图只列回归用例。M05 用的是改过的复现脚本：原版直接改写 `TURN_KEY`，不经过 `on_user_message`；改过的版本走真实的 `on_user_message`。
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

关于 B 文档索引：大多数分支带了 B 文档（`.agents/agent-docs/bugfix/...`），但没有改 `INDEX.md`。原因是 `sync_documents.py` 会把 develop 上已经过期的索引整体重排，带进几十行无关改动。rebase 后，如果上游的索引已经是最新的，可以执行 `python .agents/skills/jw-design/scripts/sync_documents.py --document <B 文档路径>`，只保留本条相关的改动；否则保持现状，并在 PR 里说明。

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


## N1-01 · fix(runtime): move expert batch session metadata I/O off the event loop

- 分支：`fix/N1-01-expert-batch-metadata-off-loop`（GitHub `yuanyujie1993/jiuwenswarm`），commit `f234fd74a`，基于 develop `96e734d91`
- 改动：3 files changed, 306 insertions(+), 17 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/server/runtime/B_20261203_2358_expert-batch-metadata-off-loop.md`, `jiuwenswarm/server/runtime/expert_team_batch.py`, `tests/unit_tests/agentserver/test_expert_team_batch.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 编排与分发`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/agentserver/test_expert_team_batch.py tests/integration/test_expert_team_batch_owner.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: 批量邀请专家团在事件循环上同步读写会话元数据
```

### Issue 正文（`bugs/N1-01/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

`org.expert_teams.add` 在 AgentServer 事件循环线程上直接做会话元数据的磁盘读写。写入使用 `sync_write=True`，会等待元数据写队列落盘。磁盘慢或队列积压时，同一进程的其它会话流式输出、心跳和 RPC 都会被卡住。

#### 触发条件

个人版或企业版的 Web 组织模式，在团队会话里用"批量添加专家团"选择器提交一次（`org.expert_teams.add`）。

#### 根因

`jiuwenswarm/server/runtime/expert_team_batch.py` 的协程里直接调用同步 I/O：
- `_add_expert_teams_in_session`：`metadata = get_session_metadata(session_id, cache_bust=True) or {}`（绕过缓存读盘），并且是在持有 `manager.get_startup_lock(session_id)` 时调用。
- `_prepare_owner`：`update_session_metadata(..., sync_write=True)`，还有 `persist_session_team_dispatch_mode` / `persist_session_team_bootstrap_mode` / `persist_session_swarmflow_config`，三者都会做读-改-写元数据。

同一文件里其它地方（`resolve_agent_group_display_identity`、`save_organization_team_identity`、`load_organization_team_identity`）都已经用 `asyncio.to_thread`，只有这几处遗漏。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N1-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N1-01-bug.png)


### PR 标题

```text
fix(runtime): move expert batch session metadata I/O off the event loop
```

### PR 正文（`bugs/N1-01/pr.md`）

````markdown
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
````


## N2-01 · fix(tools): report original line numbers in diff_files when ignoring blank lines

- 分支：`fix/N2-01-diff-ignore-blank-line-numbers`（GitHub `yuanyujie1993/jiuwenswarm`），commit `7c7b18179`，基于 develop `96e734d91`
- 改动：3 files changed, 258 insertions(+), 13 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/agents/harness/common/tools/B_20261203_2354_diff-ignore-blank-line-numbers.md`, `jiuwenswarm/agents/harness/common/tools/diff_tools.py`, `tests/unit_tests/agents/test_diff_tools.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 Agent Core harness`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/agents/test_diff_tools.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: diff_files 在 ignore_blank_lines=true 时输出的行号不是文件真实行号
```

### Issue 正文（`bugs/N2-01/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

`diff_files` 声称输出“带行号”的统一 diff（新旧双列行号）。传入 `ignore_blank_lines=true` 时，行号按“删掉空行后的列表”计数：两份文件第 5 行的 `gamma` 被报告为第 3 行。模型/用户据此跳转、`read_file offset` 或 `edit` 时会落到错误位置。

#### 触发条件

任意模式（file / text）下 `ignore_blank_lines=true`，且变更位置之前存在空行。

#### 根因

`jiuwenswarm/agents/harness/common/tools/diff_tools.py:278-297` `_prepare_lines` 在 `ignore_blank_lines` 时直接丢弃空行，只返回字符串列表，不保留原始行号；`_diff_files_sync`（:410）把该列表交给 `difflib.unified_diff`，hunk 头 `@@ -a,b +c,d @@` 中的起始行是过滤后列表的下标；`_format_numbered_diff`（:300-340）再以 hunk 头为基数递增渲染行号：

```python
for line in raw_lines:
    item = line.rstrip() if ignore_trailing_whitespace else line
    if ignore_blank_lines and not item.strip():
        continue          # 原始行号在此丢失
    processed.append(item)
```

同一 Summary 中 `Lines: N vs M` 也是过滤后的行数，而非文件行数。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N2-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-01-bug.png)


### PR 标题

```text
fix(tools): report original line numbers in diff_files when ignoring blank lines
```

### PR 正文（`bugs/N2-01/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: with ignore_blank_lines=true, diff_files numbered lines, hunk ranges and the Lines summary by the blank-stripped sequences, so a change on file line 5 was reported as line 3 and counts did not describe the files.

Root cause: _prepare_lines dropped blank lines without keeping their original positions or the original line count, and _format_numbered_diff derived line numbers from the filtered unified_diff hunk headers.

Fix: _prepare_lines also returns each kept line's original 1-based line number and the original line count. _format_numbered_diff maps per-line numbers and whole hunk ranges (start and span, keeping the N,0 empty-range convention) to original coordinates, and the Lines summary reports original file line counts. Without ignore_blank_lines the mapping is the identity, so output is byte-identical.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/agents/test_diff_tools.py`
- 结果：19 个通过；10 万组随机输入：不忽略空行时与 develop 逐字一致，忽略空行时行号、hunk 头与 `Lines` 均按原文；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：忽略空行时，hunk 区间可能包含正文中未列出的空行（该选项的预期表现）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N2-01 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-01-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档
````


## N2-02 · fix(tools): keep user todo descriptions with separator lines intact

- 分支：`fix/N2-02-user-todos-separator-data-loss`（GitHub `yuanyujie1993/jiuwenswarm`），commit `87b7ad2fe`，基于 develop `96e734d91`
- 改动：3 files changed, 205 insertions(+), 12 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/agents/harness/common/tools/B_20261203_2355_user-todos-separator-data-loss.md`, `jiuwenswarm/agents/harness/common/tools/user_todo_tool.py`, `tests/unit_tests/test_user_todo_writes.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 Agent Core harness`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/test_user_todo_writes.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: user_todos 描述含 '---' 行或标题含换行时被截断，下一次写入永久丢失
```

### Issue 正文（`bugs/N2-02/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

用户让助手记一条待办，描述里带 Markdown 分隔线（`---`，会议议程、模板常见）时，`get`/`list` 读回的描述只剩第一个 `---` 之前的内容；同一频道之后任何一次 create/update/delete 都会用截断后的列表重写文件，剩余内容永久丢失。标题含换行时同样只保留第一行。

#### 触发条件

个人版/企业版 Work 会话中使用内置工具 `user_todos`（`action=create|update`），`description` 中某一行恰为 `---`（可带尾随空白），或 `title` 含换行。

#### 根因

`jiuwenswarm/agents/harness/common/tools/user_todo_tool.py:163-179` `_serialize_todo_item` 把 `title` 原样写进 frontmatter 行、把 `description` 原样写在 `---` 块之后，不做任何转义；`_parse_todos_file`（:127-160）用

```python
r'^---\s*\n(.*?)\n---\s*\n(.*?)(?=^---\s*\n|\Z)'   # MULTILINE | DOTALL
```

切分条目：正文在遇到下一行 `---` 时就结束，于是描述中的 `---` 被当作下一条目的 frontmatter 起点；那段“frontmatter”没有 `id` 被丢弃。标题中的换行使 `title:` 行被拆开，第二行若不含 `:` 直接丢弃（若形如 `status: x` 还会被当作字段解析）。所有写操作都是“解析 → 修改 → `_write_todos_file` 全量重写”，因此截断被持久化。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N2-02 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-02-bug.png)


### PR 标题

```text
fix(tools): keep user todo descriptions with separator lines intact
```

### PR 正文（`bugs/N2-02/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: a user_todos description containing a '---' line, or a title containing a line break, was cut on read, and the next write of the channel persisted the loss.

Root cause: _serialize_todo_item wrote title and description verbatim, while _parse_todos_file splits items on any '---' line and reads frontmatter line by line, so such content was taken for an item boundary or dropped. The file is read with universal newlines, so a lone CR also ended a line.

Fix: descriptions are normalised to LF before writing. Only items the plain format cannot hold get an 'escaped: true' frontmatter marker; their values escape backslash and line breaks and their separator-like description lines get one more leading backslash. Unmarked items, including files written before this change, are read as before, and ordinary items are still written byte for byte as before.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/test_user_todo_writes.py`
- 结果：12 个通过；13 万轮随机读写：旧格式文件读回与 develop 一致，新写入无损往返；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：降级到修复前版本时，带转义标记的条目会显示转义文本（不会截断）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N2-02 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-02-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档
````


## N2-04 · fix(tools): keep read_spreadsheet row range and paging hint when truncating

- 分支：`fix/N2-04-spreadsheet-truncation-rows`（GitHub `yuanyujie1993/jiuwenswarm`），commit `0fb0db6a9`，基于 develop `96e734d91`
- 改动：3 files changed, 404 insertions(+), 32 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/agents/harness/common/tools/B_20261204_0002_spreadsheet-truncation-rows.md`, `jiuwenswarm/agents/harness/common/tools/spreadsheet_tools.py`, `tests/unit_tests/agents/test_spreadsheet_tools.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 Agent Core harness`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/agents/test_spreadsheet_tools.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: read_spreadsheet 超出 max_chars 截断后仍声称显示整页且丢失翻页提示，导致行被静默跳过
```

### Issue 正文（`bugs/N2-04/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

用默认参数（`max_rows=50`、`max_chars=30000`）读一个列较多、单元格文本较长的表格：输出头部写 “Showing rows 1-50 of 120”，但表格在第 28 行处被字符截断；末尾的 “Call read_spreadsheet with start_row=51” 提示也被截掉。模型要么认为 1-50 行都已读到，要么按头部推断从 51 行继续，第 29-50 行被静默跳过，汇总/统计结果错误。

#### 触发条件

CSV 或 Excel，单页渲染后超过 `max_chars`（10 列 × 100 字符左右的单元格、50 行即可触发；单元格上限 120 字符，默认参数下很容易超过 30000）。

#### 根因

`jiuwenswarm/agents/harness/common/tools/spreadsheet_tools.py:208-223`（CSV）与 `:304-319`（Excel）先按 `max_rows` 取整页、写好 “Showing rows a-b of N” 和翻页提示，最后才做纯字符截断：

```python
if len(output) > req.max_chars:
    output = output[:req.max_chars] + f"\n\n[Output truncated at {req.max_chars} chars.]"
```

截断不在行边界、不修正头部中的行范围，也不重新给出下一页的 `start_row`（原提示位于末尾，被一并截掉）。对比同批引入的 `docx_tools.py`，后者在截断时会计算 `last_processed_idx` 并给出续读位置。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N2-04 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-04-bug.png)


### PR 标题

```text
fix(tools): keep read_spreadsheet row range and paging hint when truncating
```

### PR 正文（`bugs/N2-04/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: when a rendered page exceeded max_chars, read_spreadsheet cut the text mid-table, kept the header 'Showing rows 1-50' and dropped the trailing next-page hint, so rows after the cut were silently skipped.

Root cause: _read_csv and _format_excel_output built the full page and then applied a plain output[:max_chars] slice, without adjusting the row range or the continuation start_row.

Fix: a shared _fit_page_output helper returns the page unchanged when it fits; otherwise it keeps the largest whole-row prefix that fits, renders the header for exactly those rows and appends a note with the next start_row (also on the last page). If even the first row (or the header) does not fit, that row is shown cut and the header marks it truncated; below the max_chars ceiling the note asks to re-read the same start_row with a larger max_chars, and at the ceiling it states the row cannot be shown in full and points to the next row when one exists.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/agents/test_spreadsheet_tools.py`
- 结果：25 个通过；2100 个随机表格：不截断时与 develop 逐字一致，按提示翻页每行恰好读到一次（含超过 100000 字符的行）；性能与 develop 持平；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：仅表头和起始行越界的提前返回路径不按 `max_chars` 截断（develop 既有）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N2-04 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-04-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档
````


## N3-01 · fix(runtime): release stream producer when consumer leaves a full buffer

- 分支：`fix/N3-01-stream-close-full-buffer-lane`（GitHub `yuanyujie1993/jiuwenswarm`），commit `f1604c9a3`，基于 develop `96e734d91`
- 改动：3 files changed, 298 insertions(+), 2 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/runtime/session/B_20261204_0007_stream-close-full-buffer-lane.md`, `jiuwenswarm/runtime/session/coordinator.py`, `tests/unit_tests/runtime/test_runtime_session_coordinator.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 多session`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/runtime/test_runtime_session_coordinator.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: 流式消费方在缓冲区满时断开，被取消的 producer 永久阻塞在终止标记 put 上，会话聊天通道被卡死
```

### Issue 正文（`bugs/N3-01/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

一次流式对话（CHAT_STREAM）在模型事件产出速度快于前端/传输消费速度、64 条有界缓冲区已满时，客户端断开（WebSocket 掉线、页面关闭、请求方 `aclose()`）。之后同一会话的所有新对话都排在一个永远不会结束的任务后面，不再开始执行；用户点“停止”也无效（`cancel_execution` 匹配 0 条），只能等会话被关闭/重建。

#### 触发条件

1. 任意走 `RuntimeSessionCoordinator.run_stream` 的调度型流式工作（CHAT_STREAM / CHAT_UNARY 等，进入会话 work lane）。
2. producer 产出速度高于消费方，`asyncio.Queue(stream_buffer_size=64)` 被填满，producer 阻塞在 `await queue.put(item)`。
3. 消费方在未读完时关闭流（断开连接）。

#### 根因

`jiuwenswarm/runtime/session/coordinator.py`（96e734d91）`_run_stream`：

消费方 `finally`（约 :914-925）在非正常结束时调用 `cancel_execution`，取消阻塞在 `queue.put(item)` 上的 producer。producer 进入 `except CancelledError`（:857-862）标记 CANCELLED 后 `raise`，随后 `finally`（:885-891）：

```python
                if terminal_item is not None:
                    await queue.put(terminal_item)
```

此时队列仍是满的，且消费方已经离开、不会再 `get()`，于是 producer 永远挂在这次 `put` 上。该 producer（经 `SessionWorkScheduler.submit_and_wait`）就是会话 lane 的 `current_task`，lane 再也不会调度下一个工作。由于 handle 已被标记为终态（CANCELLED），后续用户“停止”调用 `cancel_execution(active_only=True)` 匹配不到它，无法解救。注释“终止标记不能因缓冲区满而丢弃，否则消费方会永远等待”只考虑了消费方仍在读的情况。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N3-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-01-bug.png)


### PR 标题

```text
fix(runtime): release stream producer when consumer leaves a full buffer
```

### PR 正文（`bugs/N3-01/pr.md`）

````markdown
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
````


## N3-03 · fix(symphony): hash skillpack evidence members off the event loop

- 分支：`fix/N3-03-symphony-snapshot-off-loop`（GitHub `yuanyujie1993/jiuwenswarm`），commit `82ff853e2`，基于 develop `96e734d91`
- 改动：3 files changed, 136 insertions(+), 9 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/runtime/B_20261203_2355_symphony-snapshot-off-loop.md`, `jiuwenswarm/runtime/symphony/service.py`, `tests/unit_tests/symphony/test_skillpack_tool.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 自演进`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/symphony/test_skillpack_tool.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: submit_evolution_and_notify 在事件循环上同步哈希成员技能全部文件并 fsync 写入，阻塞整个 AgentServer
```

### Issue 正文（`bugs/N3-03/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

开启技能包经验沉淀（`symphony.orchestration.experience.enabled`）后，每次 Symphony 捕获到的执行都会在 AgentServer 事件循环上同步遍历并 sha256 每个成员技能目录下的所有文件，再带 fsync 写 JSON。成员技能带较大资源（模型、数据集）时，整个进程的其它会话流、心跳都会卡顿；spike 中两个 100 MB 资源的技能造成约 0.3 s 停顿，与技能体积线性增长。

#### 触发条件

1. 设置面板开启 SkillPack 经验沉淀（默认关闭）。
2. 一次 Symphony 编排执行结束，证据中包含若干带资源文件的成员技能。

#### 根因

`jiuwenswarm/runtime/symphony/service.py`（96e734d91）`submit_evolution_and_notify` :762-775：

```python
                snapshot = member_snapshot(
                    skills_root,
                    list(evidence.graph.get("nodes", {})),
                    load_execution_disabled_skills(skills_dir=skills_root),
                )
                CandidateScopeStore(flow.store.root).record_trace(
                    trace_id, session_id, snapshot, trusted_session_user(session_id),
                )
```

`member_snapshot` 对每个成员 `rglob` + `read_bytes()` + sha256；`record_trace` 写 JSON 并 fsync；均在 async 函数中直接调用。同一文件 `_prepare_skillpack_candidates` 已经用 `asyncio.to_thread` 包装同一个 `member_snapshot`，此处不一致。:748-751 的 `annotate_member_types` 也在循环上做 `rglob`。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N3-03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-03-bug.png)


### PR 标题

```text
fix(symphony): hash skillpack evidence members off the event loop
```

### PR 正文（`bugs/N3-03/pr.md`）

````markdown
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
````


## N3-04 · fix(symphony): localize the skillpack offer confirmation card

- 分支：`fix/N3-04-skillpack-offer-card-i18n`（GitHub `yuanyujie1993/jiuwenswarm`），commit `10848dcb8`，基于 develop `96e734d91`
- 改动：5 files changed, 213 insertions(+), 16 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/runtime/B_20261204_0001_skillpack-offer-card-i18n.md`, `jiuwenswarm/common/i18n/catalog/en.yaml`, `jiuwenswarm/common/i18n/catalog/zh.yaml`, `jiuwenswarm/runtime/symphony/service.py`, `tests/unit_tests/symphony/test_experience_flow.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 自演进`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/symphony/test_experience_flow.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: 技能包推荐确认卡片（chat.ask_user_question）文案硬编码中文，英文用户看到中文标题、选项和说明
```

### Issue 正文（`bugs/N3-04/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

英文界面用户开启技能包经验沉淀后，执行结束时弹出的“发现可复用的技能包”确认卡片全部是中文：标题、正文、“创建技能包 / 暂不创建”两个选项及其说明、追加的“检查结果 / 风险与权限 / 执行说明”段落。违反 AGENTS.md 国际化约定（AgentServer 面向用户的句子须经 `jiuwenswarm.common.i18n.t` 并同时提供 zh/en）。

#### 触发条件

1. 界面语言为英文，开启 `symphony.orchestration.experience.enabled`。
2. 一次成功执行产生可推荐的技能包候选（自动发现或对话工具触发），服务端推送 `chat.ask_user_question`。

#### 根因

`jiuwenswarm/runtime/symphony/service.py`（96e734d91）：
- `_candidate_question` :96-150 固定中文：`"header": "发现可复用的技能包"`、`"label": "创建技能包"` / `"暂不创建"`、正文 `"系统发现这套能力组合在类似任务中表现稳定…"`、兜底 `"组合技能包"`、`"根据任务需要组合使用"` 等；函数没有语言参数。
- `_notify_candidate` :880-886 追加 `"**检查结果**…"`、`"**风险与权限**…"`、`"**执行说明**"`。
- `_prepare_skillpack_candidates` :1102 `"risk"` 字段同样为中文。

前端按通用 ask_user 卡片原样渲染这些字段（`promptRouting.ts` 只按 `rail_kind` 路由，不做翻译）。同文件 :24 已导入 `resolve_preferred_language`，:423 已用于编排语言。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N3-04 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-04-bug.png)


### PR 标题

```text
fix(symphony): localize the skillpack offer confirmation card
```

### PR 正文（`bugs/N3-04/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: the reusable skill pack confirmation card pushed as chat.ask_user_question was hard-coded Chinese, so English UI users saw a Chinese header, body, options and the appended review/risk/execution sections.

Root cause: _candidate_question and _notify_candidate in runtime/symphony/service.py built the card from Chinese literals instead of the AgentServer i18n catalog and took no language.

Fix: _candidate_question accepts a language (defaulting to resolve_preferred_language()) and renders every user-visible string through t('symphony.skillpack_offer.*'); _notify_candidate resolves the preferred language once and renders the appended sections with it. New keys are added to both zh.yaml and en.yaml; the zh values match the previous literals exactly. Option values, evolution_meta and the candidate payload are unchanged.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/symphony/test_experience_flow.py`
- 结果：symphony 与 i18n 测试 501 通过；中文卡片与 develop 逐字节一致；zh/en 各新增 17 个词条；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：预览中的 `risk` 字段前端不渲染且随确认记录持久化，未改。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N3-04 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-04-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档
````


## N4-01 · fix(rea): start a single runner for concurrent install requests

- 分支：`fix/N4-01-rea-install-single-runner`（GitHub `yuanyujie1993/jiuwenswarm`），commit `03c047255`，基于 develop `96e734d91`
- 改动：3 files changed, 247 insertions(+), 2 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/gateway/channel_manager/web/B_20261203_2355_rea-install-single-runner.md`, `jiuwenswarm/gateway/channel_manager/web/rea_setup_handlers.py`, `tests/unit_tests/gateway/test_rea_setup_handlers_job_dedupe.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 Gateway`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/gateway/test_rea_setup_handlers_job_dedupe.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: 并发 rea.base.install 请求会为同一个安装任务启动两个 runner
```

### Issue 正文（`bugs/N4-01/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

两个 `rea.base.install`（或 `rea.setup.install` / `rea.enhanced.install`）请求几乎同时到达时（双击、两个浏览器标签页、同一 WS 读批次中的两帧），两个请求拿到同一个 `job_id`，但后台对这个 job 启动了两个 `_run_base_job`：`install_rea_base`（npm 下载/写配置/MCP 校验）在两个线程里对同一目录并发执行，两个 runner 交替改写同一 job 的进度与终态。

#### 触发条件

- 个人版 Web，REA 引导安装页。
- 两个同 kind 的安装 RPC 在第一个 runner 被调度执行之前都进入 `_create_job`。`web_connect` 对每个入站帧 `asyncio.create_task(self._handle_raw_message(...))`，同一读批次的两帧会在第一个 runner 之前就绪。

#### 根因

`jiuwenswarm/gateway/channel_manager/web/rea_setup_handlers.py`：

```python
## _create_job :365-386 — 去重分支返回已存在 job 的快照
        if active is not None:
            return dict(active)          # status 仍是 "queued"
## _start_job :999-1012
        payload = _create_job(kind=kind, steps=steps, plan=plan)
        if payload["status"] == "queued":   # 新建与去重两种情况都满足
            task = asyncio.create_task(runner(payload["job_id"]))
```

`_create_job` 把活跃 job（`queued`/`running`）当作去重依据，但 job 只有在 runner 首次执行 `_update_job(status="running")`（:670）之后才离开 `queued`。在这段时间里，去重分支返回的 payload 也是 `queued`，于是 `_start_job` 又为同一 `job_id` 起一个 runner。调用方无法区分“新建”与“复用”。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N4-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-01-bug.png)


### PR 标题

```text
fix(rea): start a single runner for concurrent install requests
```

### PR 正文（`bugs/N4-01/pr.md`）

````markdown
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
````


## N4-03 · fix(config): store auto-harness config with owner-only permissions

- 分支：`fix/N4-03-auto-harness-token-file-mode`（GitHub `yuanyujie1993/jiuwenswarm`），commit `0a67318e6`，基于 develop `96e734d91`
- 改动：3 files changed, 153 insertions(+)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/common/config_panel/B_20261203_2356_auto-harness-token-file-mode.md`, `jiuwenswarm/common/config_panel/tui_models_handlers.py`, `tests/unit_tests/common/test_tui_auto_harness_config_permissions.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 AutoHarness`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/common/test_tui_auto_harness_config_permissions.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: TUI 保存的 GitCode Access Token 以 0644 明文写入 auto-harness/config.yaml
```

### Issue 正文（`bugs/N4-03/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

在 TUI 配置面板设置 “GitCode Access Token”（`auto_harness_gitcode_access_token`）后，token 以明文写入 `<数据根>/auto-harness/config.yaml`，文件权限为 0644（umask 022 时），同机其它用户可读。同一模块写 `.env` 时已收紧为 0600（b9a864237、80bae6b1b 的修复理由正是“避免明文密钥 0644 暴露”）。

#### 触发条件

POSIX（Linux/macOS），常见 umask 022；TUI `config.set` 携带 `auto_harness_gitcode_access_token`，或设置用户名/邮箱时文件已含 token（每次 `_save_auto_harness_config` 都会重写整个文件）。

#### 根因

`jiuwenswarm/common/config_panel/tui_models_handlers.py:200-206`：

```python
def _save_auto_harness_config(config: dict[str, Any]) -> None:
    _AUTO_HARNESS_CONFIG_DIR.mkdir(parents=True, exist_ok=True)
    _AUTO_HARNESS_CONFIG_FILE.write_text(
        yaml.dump(config, ...), encoding="utf-8"
    )
```

`Path.write_text` 按 umask 创建文件，且对已存在的文件不改权限；`gitcode.access_token` 明文落在其中（`_update_auto_harness_gitcode_access_token` :235-241）。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N4-03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-03-bug.png)


### PR 标题

```text
fix(config): store auto-harness config with owner-only permissions
```

### PR 正文（`bugs/N4-03/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: the TUI config.set path writes the plaintext GitCode access token to <data_root>/auto-harness/config.yaml, which ends up 0644 under a typical umask and is readable by other local users.

Root cause: _save_auto_harness_config used Path.write_text, which creates the file per umask and never changes the mode of an existing file, unlike the .env path in the same module that is tightened to 0600.

Fix: create the file as 0600 and strip the group/other bits of an existing file before writing, mirroring persist_env_updates. Owner bits are kept, so a file the user made read-only stays read-only and the write still fails as before. The write itself and the YAML format are unchanged.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/common/test_tui_auto_harness_config_permissions.py`
- 结果：4 个通过（修复前全部失败）；9 种原始权限实测只收紧、不放宽，只读文件仍写入失败；相关 182 通过；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：文件属于其他用户但本用户可写时，chmod 会报 EPERM（与 `.env` 处理一致）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N4-03 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-03-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档
````


## N4-04 · fix(config): reload committed YAML switches when TUI models sync fails

- 分支：`fix/N4-04-config-sync-failure-reload`（GitHub `yuanyujie1993/jiuwenswarm`），commit `fef08958e`，基于 develop `96e734d91`
- 改动：3 files changed, 168 insertions(+), 27 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenswarm/common/config_panel/B_20261203_2356_config-sync-failure-reload.md`, `jiuwenswarm/common/config_panel/tui_models_handlers.py`, `tests/unit_tests/common/test_tui_config_set_partial_failure_reload.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 TUI`
- 本地复核：`PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest tests/unit_tests/common/test_tui_config_set_partial_failure_reload.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: TUI config.set 同步 models/embed 失败时，已写入 config.yaml 的开关不会触发 AgentServer 热重载
```

### Issue 正文（`bugs/N4-04/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

TUI 一次 `config.set` 同时修改 YAML 开关（如 `permissions_enabled`、`preferred_language`、`skill_evolution`）和模型字段（`model` / `api_base` / 多模态 / embed）。如果模型段的 `update_config` 事务失败，前端收到 `CONFIG_SYNC_FAILED`，但这时开关已经写入 config.yaml。AgentServer 没有收到 `AGENT_RELOAD_CONFIG`，继续按旧值运行，直到下一次成功的 config.set 或重启。`config.get` 读到的却是新值，界面显示和实际运行行为对不上。

#### 触发条件

同一请求里既有 `CLI_CONFIG_YAML_SETTERS` 键，又有模型/多模态/embed 键，且 `update_config(_sync_models_embed)` 抛异常（配置写锁超时、磁盘错误、校验失败等）。

#### 根因

`jiuwenswarm/common/config_panel/tui_models_handlers.py`：
- :665-687 逐个调用 YAML setter，每个都立即落盘（`yaml_updated`）。
- :821-847 模型段失败分支：

```python
        except Exception as e:
            logger.warning("[cli config.set] failed to sync models/embed: %s", e)
            if env_updates:
                ... persist_env_updates ...
            await channel.send_response(..., code="CONFIG_SYNC_FAILED")
            return            # 没有调度 reload
```

- :860-886 `_schedule_config_reload()` 定义在这个分支之后。`.env` 写失败分支专门调用了它，并注明“config.yaml 已落盘时仍需触发 reload，避免部分失败留下未生效的 YAML”。CONFIG_SYNC_FAILED 分支遇到的是同一种部分失败，却没有处理。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N4-04 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-04-bug.png)


### PR 标题

```text
fix(config): reload committed YAML switches when TUI models sync fails
```

### PR 正文（`bugs/N4-04/pr.md`）

````markdown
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
- 结果：3 个通过（2 个在修复前失败）；相关 181 通过；与 N4-03 合并无冲突；改动行与分支覆盖 100%；spike 通过。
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
````


## N5-01 · fix(jiuwenbox): clear enabled prefix and state when deleting a proxy route

- 分支：`fix/N5-01-proxy-delete-clears-route-state`（GitHub `yuanyujie1993/jiuwenswarm`），commit `6f9861e92`，基于 develop `96e734d91`
- 改动：3 files changed, 218 insertions(+), 1 deletion(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenbox/proxy/B_20261203_2358_proxy-delete-clears-route-state.md`, `jiuwenbox/src/jiuwenbox/proxy/inference_privacy_proxy_manager.py`, `jiuwenbox/tests/unit/test_proxy_manager_delete_clears_route_state.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 Sandbox`
- 本地复核：`PYTHONPATH=jiuwenbox/src:. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest jiuwenbox/tests/unit/test_proxy_manager_delete_clears_route_state.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: 删除代理路由不清理运行态启用集合与 route_states，同名重建的路由显示 stopped 却立即转发（带新 key），且已删路由阻止全局监听停止
```

### Issue 正文（`bugs/N5-01/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

1. 删除一条运行中的路由（如 `/openai`）后，再用 `POST /api/v1/proxies` 以同一 path_prefix 新建路由：接口返回 `state: stopped`，`GET /proxies/openai` 也是 `stopped`，但发往 `/openai/...` 的请求已经被转发到新 target 并注入新 api_key。运维以为路由未启用，实际流量已放行。
2. 删除一条运行中的路由后，把剩余路由全部 stop：全局代理监听端口仍在运行（`route_states` 中已删路由仍为 RUNNING，被计入启用数）。

#### 触发条件

policy 启用 `inference_privacy_proxies`（listen_port>0），至少两条路由（删除最后一条会走 N5-02 的路径），其中被删除的那条处于 running。

#### 根因

`jiuwenbox/src/jiuwenbox/proxy/inference_privacy_proxy_manager.py:530-560` `delete_proxy` 只做：

```python
global_instance.config.routes.pop(route_idx)
global_instance.add_log(f"Deleted route: {name}")
```

- 没有调用 `global_instance.proxy.disable_route(path_prefix)`：运行中的 `InferencePrivacyProxy._enabled_routes` 里仍有该 prefix。由于 live proxy 与 manager 共享同一个 `config` 对象（`start_proxy` :377 `InferencePrivacyProxy(global_instance.config, ...)`），`create_proxy` 把同名路由 append 回 `config.routes`（:308-318）后，`_match_route`（`inference_privacy_proxy.py:189-190`）立刻命中并转发，而 `create_proxy` 写入的 route state 是 STOPPED。
- 没有 `route_states.pop(name)`：`get_enabled_route_count()`（:191-192）继续把已删路由算作 RUNNING，`stop_proxy` 中 `enabled_count == 0` 的停监听分支（:434-441）永远不触发。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N5-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-01-bug.png)


### PR 标题

```text
fix(jiuwenbox): clear enabled prefix and state when deleting a proxy route
```

### PR 正文（`bugs/N5-01/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: after deleting a running route, a route re-created under the same prefix reported stopped but already forwarded traffic with its new api_key, and stopping every remaining route no longer stopped the global listener.

Root cause: delete_proxy only removed the route from config.routes. The live proxy shares that config and kept the prefix in its enabled set, and route_states kept counting the deleted route as RUNNING.

Fix: disable the removed prefix on the live proxy and drop its route state. The listener is not stopped inside delete_proxy, since awaiting proxy.stop() under the manager lock can block on idle keep-alive client connections.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`jiuwenbox/tests/unit/test_proxy_manager_delete_clears_route_state.py`
- 结果：6 个通过（4 个在修复前失败）；与 N5-02、N5-04 合并后，随机生命周期测试串行与并发各 150 组 0 违规；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：删除唯一 running 路由、其余已停止时监听保留，但不转发、不注入 key（与 develop 一致）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N5-01 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-01-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档
````


## N5-02 · fix(jiuwenbox): keep global proxy after deleting the last route

- 分支：`fix/N5-02-proxy-readd-after-last-delete`（GitHub `yuanyujie1993/jiuwenswarm`），commit `29682da5f`，基于 develop `96e734d91`
- 改动：3 files changed, 248 insertions(+), 5 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenbox/proxy/B_20261203_2359_proxy-readd-after-last-delete.md`, `jiuwenbox/src/jiuwenbox/proxy/inference_privacy_proxy_manager.py`, `jiuwenbox/tests/unit/test_proxy_manager_readd_after_last_delete.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 Sandbox`
- 本地复核：`PYTHONPATH=jiuwenbox/src:. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest jiuwenbox/tests/unit/test_proxy_manager_readd_after_last_delete.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: 删除最后一条代理路由会销毁全局代理并丢失 listen_port，之后 POST /proxies 恒返回 503，只能重启服务恢复
```

### Issue 正文（`bugs/N5-02/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

policy 已启用推理隐私代理（`listen_port > 0`），运维通过 API 删除了当前唯一的路由（例如准备换成另一条）。之后 `POST /api/v1/proxies` 返回 `503 Proxy service is not started`，`GET /api/v1/proxies` 也是 503。README 写明"Creating routes via API requires valid listen_host and listen_port > 0"，而 policy 中这两项仍然有效；只有重启 jiuwenbox 才能恢复热插拔。

#### 触发条件

1. policy `inference_privacy_proxies.listen_port > 0` 且至少一条路由（启动时 `load_from_policy` 创建全局代理）。
2. 通过 `DELETE /api/v1/proxies/{name}` 删掉最后一条路由。
3. 再调用 `POST /api/v1/proxies`。

#### 根因

- `jiuwenbox/src/jiuwenbox/proxy/inference_privacy_proxy_manager.py:548-558`：路由清空时 `del self._proxies["default"]`，listen_host/listen_port 随实例一起丢失（policy 中的值只在启动时 `load_from_policy` 读取一次，`server/proxy_manager.py:48-49`）。
- `jiuwenbox/src/jiuwenbox/server/routes/proxy.py:69-82`：`_require_proxy_service()` 以 `_proxies["default"]` 是否存在判断服务是否启动，全部管理接口（含 create）直接 503。即使绕过该检查，路由层构造的 `InferencePrivacyProxyConfig(routes=[...])` 默认 `listen_port=0`（`inference_privacy_proxy.py:106`），`create_proxy` 也会拒绝（:292-296）。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N5-02 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-02-bug.png)


### PR 标题

```text
fix(jiuwenbox): keep global proxy after deleting the last route
```

### PR 正文（`bugs/N5-02/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: with the inference privacy proxy enabled by policy, deleting the only route made every later proxy management call, including POST /api/v1/proxies, return 503 until jiuwenbox was restarted.

Root cause: delete_proxy removed the global proxy instance when no routes remained, losing the policy listen_host/listen_port that is only read at startup, and the REST layer treats a missing instance as an unstarted service.

Fix: when the last route is deleted, stop the listener and reset route and runtime state but keep the global instance, so routes can be added and started again. A proxy that was never configured still returns 503.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`jiuwenbox/tests/unit/test_proxy_manager_readd_after_last_delete.py`
- 结果：新增用例在修复前失败、修复后通过；与 N5-01、N5-04 合并后三个 spike 通过；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：见 B 文档。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N5-02 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-02-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档
````


## N5-03 · fix(jiuwenbox): reject CIDR ranges and keep public IPv6 hosts in Lite egress allow-list

- 分支：`fix/N5-03-lite-cidr-allowlist`（GitHub `yuanyujie1993/jiuwenswarm`），commit `28a683d28`，基于 develop `96e734d91`
- 改动：5 files changed, 218 insertions(+), 7 deletions(-)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenbox/server/B_20261203_2353_lite-cidr-allowlist.md`, `jiuwenbox/README.md`, `jiuwenbox/README_CN.md`, `jiuwenbox/src/jiuwenbox/server/runtime/lite.py`, `jiuwenbox/tests/unit/test_lite_runtime.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 Sandbox`
- 本地复核：`PYTHONPATH=jiuwenbox/src:. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest jiuwenbox/tests/unit/test_lite_runtime.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: Lite runtime 把 egress.allowed_ips 的 CIDR 截成网络地址单点、IPv6 条目静默丢弃，沙箱创建成功但允许的网段实际不可达
```

### Issue 正文（`bugs/N5-03/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

`runtime: lite`、`network.mode: isolated` 的 policy 中写 `allowed_ips: ["1.1.1.0/24"]`（README 第 485 行：allowed_ips 为 CIDR 规则），沙箱创建成功（READY），但沙箱内访问 1.1.1.1 等网段内任何主机都被 enclio 代理拒绝；唯一被放行的是几乎不会是主机的 `1.1.1.0`。IPv6 条目（如 `2606:4700:4700::1111/128`）则被静默丢弃，创建同样成功。用户看到的是"策略允许但连不上"，没有任何创建期报错。

#### 触发条件

1. jiuwenbox policy 顶层 `runtime: lite`，`network.mode: isolated`。
2. `network.egress.allowed_ips` 含前缀长度 < 32 的公网 IPv4 CIDR，或含 IPv6 条目（同时还有其他可用条目使 allow-list 非空）。

#### 根因

`jiuwenbox/src/jiuwenbox/server/runtime/lite.py:504-536` `_endpoints_from_egress`：

```python
for cidr in egress.allowed_ips or ():
    address = str(cidr).split("/", 1)[0]
    if ":" in address or address in ("0.0.0.0", "::"):
        continue  # engine endpoints are IPv4 hosts
    if _ip_is_blocked(address, egress.blocked_ips):
        continue
    out.extend(Endpoint(kind="ip", address=address, port=p) for p in ports)
```

直接丢掉前缀长度，把网段当成单个主机；IPv6 被 `continue` 掉。enclio 代理只放行精确的 `(kind, address, port)`（`enclio/_proxy.py` `connect_endpoint`: `if target not in rules: raise PermissionError`）。`check_deployment` 的 compile_plan 预检只校验 `1.1.1.0` 是公网地址，所以不会在创建期失败——与该文件"不能 fail 在首次 exec、要在 create 时明确拒绝"的设计意图（:582-600 注释）相悖。`blocked_ips` 优先级判断也只看网络地址，同样不准确。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N5-03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-03-bug.png)


### PR 标题

```text
fix(jiuwenbox): reject CIDR ranges and keep public IPv6 hosts in Lite egress allow-list
```

### PR 正文（`bugs/N5-03/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: with runtime lite and isolated network mode, allowed_ips such as 1.1.1.0/24 were silently truncated to the network address (only 1.1.1.0 allowed) and IPv6 entries were silently dropped, while sandbox creation still succeeded.

Root cause: _endpoints_from_egress split each entry on '/' and discarded the prefix length, and skipped any address containing ':'. The engine admits exact (kind, address, port) endpoints only, so the create-time compile_plan preflight saw a valid public host and did not fail.

Fix: parse entries with ipaddress.ip_network. Entries whose network address is unspecified (0.0.0.0, ::, 0.0.0.0/0, ::/0), non-public IPv6 entries and unparseable entries are still ignored as on develop. Single-address entries become host endpoints, so public IPv6 hosts, which the engine supports, are now allowed as the policy intends. Multi-address ranges are kept as CIDR text and check_deployment rejects them with a clear PolicyValidationError (Lite accepts only single-host public IPs), unless the whole range lies inside a blocked_ips rule. Because start and restart re-run create, an existing Lite sandbox whose stored policy contains such ranges must be recreated. README (en/zh) documents the constraint.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`jiuwenbox/tests/unit/test_lite_runtime.py`
- 结果：88 个通过；23 种配置探针与 develop 对比，只有公网网段被拒、公网 IPv6 单主机放行两处变化；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：已有 Lite 沙箱的 policy 若含公网网段，start/restart 会失败，需要重建；`1.1.1.1/33` 这类非法前缀改为丢弃。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N5-03 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-03-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档
````


## N5-04 · fix(jiuwenbox): keep running proxy routes enabled after route update

- 分支：`fix/N5-04-proxy-update-keeps-routes-enabled`（GitHub `yuanyujie1993/jiuwenswarm`），commit `f04341b7a`，基于 develop `96e734d91`
- 改动：3 files changed, 195 insertions(+)
- 改动文件：`.agents/agent-docs/bugfix/jiuwenbox/proxy/B_20261203_2357_proxy-update-keeps-routes-enabled.md`, `jiuwenbox/src/jiuwenbox/proxy/inference_privacy_proxy_manager.py`, `jiuwenbox/tests/unit/test_proxy_manager_update_keeps_routes.py`
- Issue 模板“分支 / 模块”建议：`develop` → `【通用】 Sandbox`
- 本地复核：`PYTHONPATH=jiuwenbox/src:. JIUWENSWARM_DATA_DIR=$(mktemp -d) .venv/bin/python -m pytest jiuwenbox/tests/unit/test_proxy_manager_update_keeps_routes.py -q -p no:cacheprovider --no-cov`

### Issue 标题

```text
[Bug]: 运行中更新任一代理路由（PUT /proxies/{name}）后全局代理重建但未重新启用路由，所有路由仍显示 running 却全部返回 404
```

### Issue 正文（`bugs/N5-04/issue.md`）

> 行号对应 develop `96e734d91`。

#### 现象

推理隐私代理运行时，调用 `PUT /api/v1/proxies/{name}` 更新任意一条路由（如轮换 api_key、改 target），接口返回 200、`state=running`，`GET /proxies` 里所有路由也都是 `running`；但此后发往代理端口的所有请求（不仅是被更新的那条，其它路由同样）都返回 `404 No route matched`。只有对每条路由先 stop 再 start（或重启服务）才能恢复。

#### 触发条件

1. policy 配置 `inference_privacy_proxies.listen_port > 0`，启动时 `load_from_policy` 创建并 start 全部路由（或通过 API start 过路由）。
2. 对任一路由调用 `PUT /api/v1/proxies/{name}`。

#### 根因

`jiuwenbox/src/jiuwenbox/proxy/inference_privacy_proxy_manager.py:480-517`（develop HEAD）：

```python
was_running = global_instance.state == ProxyState.RUNNING
if was_running:
    ...
    await global_instance.proxy.stop()
    global_instance.proxy = None
...
if was_running:
    proxy = InferencePrivacyProxy(global_instance.config, log_callback=global_instance.add_log)
    await proxy.start()
    global_instance.proxy = proxy
    global_instance.state = ProxyState.RUNNING
```

路由是否转发由 `InferencePrivacyProxy._enabled_routes`（`inference_privacy_proxy.py:123,135-150,189-190`）决定，只在 `start_proxy` 里 `enable_route()` 加入。`update_proxy` 新建的 proxy 实例 `_enabled_routes` 为空，又没有按 `route_states` 中为 RUNNING 的路由重新 `enable_route`，于是 `_match_route` 对任何路径都返回 None。`route_states` 不变，API 继续报告 running。

#### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N5-04 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-04-bug.png)


### PR 标题

```text
fix(jiuwenbox): keep running proxy routes enabled after route update
```

### PR 正文（`bugs/N5-04/pr.md`）

````markdown
**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: PUT /api/v1/proxies/{name} on a running inference privacy proxy left every route reporting running while the restarted listener answered 404 for all paths.

Root cause: update_proxy rebuilt the InferencePrivacyProxy instance, whose enabled-route set starts empty, and never re-enabled the routes whose route_states were RUNNING.

Fix: before starting the new listener, re-enable exactly the routes recorded as RUNNING. Stopped routes stay disabled.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`jiuwenbox/tests/unit/test_proxy_manager_update_keeps_routes.py`
- 结果：4 个通过（2 个在修复前失败）；与 N5-01、N5-02 合并后随机测试 0 违规；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：重启时端口被占用，路由仍显示 running，需先 stop 再 start（develop 既有）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N5-04 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-04-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档
````

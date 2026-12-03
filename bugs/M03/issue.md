### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 编排与分发

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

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

#### 最小复现脚本

在仓库根目录保存为 `M03_reused_instance_keeps_baked_role.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束。脚本还检查了首启 prompt 中保留的角色文本，这部分按设计保持不变，所以修复后脚本仍会报 FAIL，以修复 PR 的回归用例为准：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python M03_reused_instance_keeps_baked_role.py
```

<details><summary>M03_reused_instance_keeps_baked_role.py</summary>

```python
"""M03 spike: a reused group-org instance keeps the role text / enable_organization baked at first launch.

Real code exercised: group_org_bootstrap.ensure_member_instance, _sync_reused_member_role,
_set_member_instance_silence, _restore_followup_tool, and
openjiuwen OrganizationRuntimeManager.ensure_control_tools.

Stubbed: the launcher (ExpertOrgLauncher.launch needs config, an AgentGroup package and an LLM).
_FakeLauncher reproduces only the spec mutation from
jiuwenswarm/agents/harness/team/expert_org/launcher.py:1122-1139 (copied):
    spec.enable_organization = enable_organization
    spec.leader.prompt = (spec.leader.prompt or "") + "\n" + leader_prompt_suffix
spec.leader.prompt becomes the leader's member_prompt (TeamBackend(leader_prompt=...) ->
spawn_member(prompt=...) -> member_prompt.md), so it stays in the live instance after reuse.

Run from repo root: PYTHONPATH=. .venv/bin/python <this file>
"""
import asyncio
import os
import sys
import tempfile
from types import SimpleNamespace

_tmp = tempfile.mkdtemp(prefix="M03-")
os.environ.setdefault("JIUWENSWARM_DATA_DIR", _tmp)
os.environ["HOME"] = _tmp

from jiuwenswarm.agents.swarm import group_org_bootstrap as bootstrap  # noqa: E402
from openjiuwen.agent_teams.organization.runtime import OrganizationRuntimeManager  # noqa: E402

SESSION = "web_group_m03"
MEMBER = {"kind": "agent_group", "id": "technology-insight", "member_name": "insight",
          "display_name": "技术洞察专家团"}
OWNER_MARK = "[SWARM GROUP ORGANIZATION OWNER"
SILENCE_MARK = "[SWARM GROUP ORGANIZATION MEMBER — DO NOT REPLY]"
FOLLOWUP_MARK = "[SWARM GROUP FOLLOW-UP]"


class _Builder:
    def __init__(self):
        self.sections = {}

    def remove_section(self, name):
        self.sections.pop(name, None)

    def add_section(self, section):
        self.sections[section.name] = section.content["en"]


class _Harness:
    def __init__(self):
        self.tools = {}
        self.system_prompt_builder = _Builder()

    def add_tool(self, tool):
        name = getattr(tool, "name", None) or getattr(getattr(tool, "card", None), "name", None) \
            or type(tool).__name__
        self.tools[name] = tool

    def remove_tool(self, name):
        self.tools.pop(name, None)


class _Pool:
    def __init__(self):
        self.entries = {}

    async def get(self, team_id):
        return self.entries.get(team_id)


class _FakeLauncher:
    def __init__(self, pool):
        self.pool = pool
        self.calls = 0

    async def launch(self, *, team_id, session_id, enable_organization=None,
                     leader_prompt_suffix="", **_kw):
        self.calls += 1
        leader = SimpleNamespace(prompt="Base leader prompt.")
        spec = SimpleNamespace(metadata={"capabilities": []}, leader=leader,
                               agents={"leader": SimpleNamespace(rails=[])},
                               enable_organization=True)
        # copied from launcher.py:1122-1139
        if enable_organization is not None:
            spec.enable_organization = enable_organization
        if leader_prompt_suffix:
            spec.leader.prompt = (spec.leader.prompt or "") + "\n" + leader_prompt_suffix
        agent = SimpleNamespace(spec=spec, harness=_Harness(),
                                team_backend=SimpleNamespace(is_leader=True, team_name=team_id))
        self.pool.entries[team_id] = SimpleNamespace(current_session_id=session_id, agent=agent)
        return SimpleNamespace(team_id=team_id)


def effective_prompt(agent):
    return agent.spec.leader.prompt + "\n" + "\n".join(agent.harness.system_prompt_builder.sections.values())


async def org_join(runtime, launcher, *, is_owner):
    """What _join_organization (group_org_bootstrap.py:3111-3149) does for one proxy."""
    team_id = await bootstrap.ensure_member_instance(
        runtime=runtime, launcher=launcher, session_id=SESSION, outer_team_id="outer",
        member=MEMBER, is_owner=is_owner, organization_id="gorg-x")
    await bootstrap._set_member_instance_silence(runtime, team_id, SESSION, silent=not is_owner)
    return (await runtime.pool.get(team_id)).agent


async def main():
    failures = 0

    # A: round 1 insight is a member, round 2 insight is the owner (same session, live instance reused)
    pool = _Pool(); runtime = SimpleNamespace(pool=pool); launcher = _FakeLauncher(pool)
    await org_join(runtime, launcher, is_owner=False)
    agent = await org_join(runtime, launcher, is_owner=True)
    p = effective_prompt(agent)
    bad = SILENCE_MARK in p and OWNER_MARK in p
    failures += bad
    print(f"{'FAIL' if bad else 'OK  '} A member->owner: launches={launcher.calls} "
          f"has_owner_text={OWNER_MARK in p} still_has_member_silence={SILENCE_MARK in p} "
          f"(silence baked in leader.prompt: {SILENCE_MARK in agent.spec.leader.prompt})")

    # B: round 1 owner, round 2 plain member
    pool = _Pool(); runtime = SimpleNamespace(pool=pool); launcher = _FakeLauncher(pool)
    await org_join(runtime, launcher, is_owner=True)
    agent = await org_join(runtime, launcher, is_owner=False)
    p = effective_prompt(agent)
    has_tool = "complete_team_run" in agent.harness.tools
    bad = OWNER_MARK in p and SILENCE_MARK in p
    failures += bad
    print(f"{'FAIL' if bad else 'OK  '} B owner->member: launches={launcher.calls} "
          f"still_has_owner_text={OWNER_MARK in p} has_member_silence={SILENCE_MARK in p} "
          f"complete_team_run_mounted={has_tool} (owner text says 'Only then call complete_team_run')")

    # C: instance first launched by a post-organization follow-up (e.g. after a restart),
    #    next multi-@ round reuses it as the owner
    pool = _Pool(); runtime = SimpleNamespace(pool=pool); launcher = _FakeLauncher(pool)
    team_id = await bootstrap.ensure_member_instance(
        runtime=runtime, launcher=launcher, session_id=SESSION, outer_team_id="outer",
        member=MEMBER, is_owner=False, enable_organization=False,
        leader_prompt_suffix=bootstrap._FOLLOWUP_PROMPT_SUFFIX)          # as _run_instance_followup :2039
    agent = (await pool.get(team_id)).agent
    bootstrap._restore_followup_tool(agent, session_id=SESSION, member_name="insight", had_tool=False)
    agent = await org_join(runtime, launcher, is_owner=True)
    p = effective_prompt(agent)
    manager = OrganizationRuntimeManager.__new__(OrganizationRuntimeManager)
    before = set(agent.harness.tools)
    await manager.ensure_control_tools(agent, session_id=SESSION)
    mounted_org = sorted(set(agent.harness.tools) - before)
    bad = agent.spec.enable_organization is False or (FOLLOWUP_MARK in p and OWNER_MARK in p)
    failures += bad
    print(f"{'FAIL' if bad else 'OK  '} C follow-up->owner: launches={launcher.calls} "
          f"spec.enable_organization={agent.spec.enable_organization} "
          f"org_control_tools_mounted={mounted_org or 'NONE'} "
          f"followup_text('round is finished')={FOLLOWUP_MARK in p} owner_text={OWNER_MARK in p}")

    print("RESULT:", "FAIL (bug reproduced)" if failures else "PASS")
    return 1 if failures else 0


if __name__ == "__main__":
    sys.exit(asyncio.run(main()))
```

</details>

#### 实际输出

在 develop `ff079ac0e` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![M03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M03-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `ff079ac0e`

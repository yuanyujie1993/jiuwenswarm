> 行号对应 develop `9186c085c`。

### 现象

同一个群聊会话里，一个专家团代理的组织实例只在第一次 launch 时创建，之后各轮都复用这个实例。第一次 launch 时，当轮的角色文本会被拼进 `spec.leader.prompt`，成为 leader 的私有 member prompt；`enable_organization` 也在这时写定。复用时只增删了命名 prompt section 和 `complete_team_run` 工具，烘焙进去的文本和开关保持不变。结果如下：
- 上一轮是成员、这一轮是 Owner：leader 同时看到“你不是 Owner，DO NOT REPLY，没有 OPEN 子任务就结束本轮”和“你是 Owner，MANDATORY”两段指令。
- 上一轮是 Owner、这一轮是成员：Owner 指令（“Only then call complete_team_run”）仍在，但 `complete_team_run` 工具已被移除。
- 实例最早由组织结束后的 follow-up 拉起（`enable_organization=False`），下一轮多 @ 时复用为 Owner：`spec.enable_organization` 仍为 False，openjiuwen 的 `ensure_control_tools` / `ensure_team_binding` 直接返回，不挂载 org_* 工具。Owner 无法协调组织，这一轮只能靠 watchdog 或超时收尾。

### 触发条件

- 场景 A/B：同一会话内连续两轮多 @ 组织（例如 `@insight @business` 后接 `@business @insight`），Owner 按 mention 顺序在两个专家团之间切换（见 `record_organization_plan`，测试 `test_group_org_bootstrap.py:600-634` 中 round-1 的 owner 是 insight、round-2 是 business）。两轮之间实例都在 pool 中存活，且 `current_session_id` 相同。
- 场景 C：组织轮结束后服务重启，或实例被逐出 pool。用户随后单 @ 该专家团，`saved_organization_instance` 读到落盘记录后走 `run_instance_followup`，此时以 `enable_organization=False` 和 `_FOLLOWUP_PROMPT_SUFFIX` 新 launch 实例。之后同一会话再发起多 @ 组织，该实例被选为 Owner（或成员）。

### 根因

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

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![M03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M03-bug.png)

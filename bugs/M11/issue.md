> 行号对应 develop `9186c085c`。

### 现象

配置了 `acp_agents` 的 code 模式团队里，多个成员共用同一个 `acp_chat` 模块级单例。后注册的成员会把共享 card 的 id 改成自己的 `acp_chat_<owner>`。只要这个成员先收尾（`teardown_tools`），其它仍在运行的成员再调用 `acp_chat` 就会报 `Tool instance not found in resource_mgr: acp_chat_<另一个成员>`。

### 触发条件

1. `config.yaml` 配置了至少一个 `acp_agents.<name>`，使 `swarm.code_extra_tools` 的 `acp_enabled=True`（`config_specs.py:611`）。
2. 使用 code profile 的团队（`_CODE_TOOL_NAMES` 含 `CODE_EXTRA_TOOLS`，`config_specs.py:183-199`），同一进程中有 ≥2 名成员。
3. 成员 B 在成员 A 之后建好（B 改写了共享 card id），B 先结束本轮并执行 `AbilityManager.teardown_tools()`。
4. A 之后调用 `acp_chat`，查不到工具实例。

### 根因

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

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![M11 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M11-bug.png)

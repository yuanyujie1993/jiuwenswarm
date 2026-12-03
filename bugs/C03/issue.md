> 行号对应 develop `9186c085c`。

### 现象

定时任务（cron）会话只要不是 LOCAL 模式，模型调用 `write_memory` 都会被拦截，返回
`Cron execution sessions require a protected sandbox for this tool.`。沙箱已按要求把 cron 目录只读挂载时也一样。
同族的 `edit_memory`、`read_memory` 不受影响，所以定时任务能读记忆、能改已有条目，却不能新写。

### 触发条件

1. Agent 以 SANDBOX 模式运行（jiuwenbox），或 sysop card 为 None。
2. 会话是定时任务执行会话（`_is_cron_execution_session` 为真）。
3. 记忆启用，模型调用 `write_memory`。DeepAgent 默认注册该工具，见 `openjiuwen/harness/deep_agent.py:260`，以及 `interface_deep.py:15382-15391` 的恢复逻辑。

### 根因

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

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![C03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C03-bug.png)

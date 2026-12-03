### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 定时

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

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

#### 最小复现脚本

在仓库根目录保存为 `C03_cron_rail_write_prefix.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python C03_cron_rail_write_prefix.py
```

<details><summary>C03_cron_rail_write_prefix.py</summary>

```python
"""C03 spike: CronStorageRail treats `write_memory` as the external `write` tool.

Imports the real CronStorageRail and drives before_tool_call with a cron session
under a *protected* jiuwenbox sandbox card (cron dir bound read-only). Only the
SysOperation card is faked (SimpleNamespace), same as the repo's unit test.

Run from repo root:
  JIUWENSWARM_DATA_DIR=<scratch> HOME=<scratch> PYTHONPATH=. .venv/bin/python <this file>
Exits 1 when a non-file tool (write_memory) is blocked.
"""
import asyncio
import sys
from types import SimpleNamespace

from openjiuwen.core.foundation.llm import ToolCall
from openjiuwen.core.single_agent.rail.base import AgentCallbackContext, ToolCallInputs
from openjiuwen.core.sys_operation import OperationMode

from jiuwenswarm.agents.harness.common.rails.cron_storage_rail import CronStorageRail


def protected_card(mode):
    from agent_gateway.common.paths import get_gateway_cron_dir

    directory = str(get_gateway_cron_dir().resolve())
    policy = {"filesystem_policy": {"bind_mounts": [
        {"host_path": directory, "sandbox_path": directory, "mode": "ro"},
    ]}}
    launcher = SimpleNamespace(sandbox_type="jiuwenbox", extra_params={"policy": policy})
    return SimpleNamespace(mode=mode, gateway_config=SimpleNamespace(launcher_config=launcher))


async def blocked(tool_name, card):
    rail = CronStorageRail(lambda: True, lambda: card)
    call = ToolCall(id="c1", name=tool_name, type="function", arguments="{}")
    ctx = AgentCallbackContext(agent=None, inputs=ToolCallInputs(tool_call=call, tool_name=tool_name))
    await rail.before_tool_call(ctx)
    return bool(ctx.extra.get("_skip_tool"))


async def main():
    card = protected_card(OperationMode.SANDBOX)
    # (tool, expected_blocked, note)
    cases = [
        ("write_memory", False, "memory tool, not a client file write"),
        ("edit_memory", False, "control: sibling memory tool"),
        ("read_memory", False, "control"),
        ("bash", False, "control: sysop tool under protected sandbox"),
        ("write", True, "control: ACP client write (intended target)"),
        ("write_text_file", True, "control: ACP client write"),
    ]
    bad = 0
    for tool, expected, note in cases:
        got = await blocked(tool, card)
        ok = got == expected
        bad += not ok
        print(f"{'OK  ' if ok else 'FAIL'} cron+protected sandbox: {tool:16s} blocked={got} expected={expected}  ({note})")
    return bad


if __name__ == "__main__":
    sys.exit(1 if asyncio.run(main()) else 0)
```

</details>

#### 实际输出

在 develop `ff079ac0e` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![C03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C03-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `ff079ac0e`

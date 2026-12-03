### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 Agent Core harness

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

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

#### 最小复现脚本

在仓库根目录保存为 `M11_acp_chat_not_stateless.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python M11_acp_chat_not_stateless.py
```

<details><summary>M11_acp_chat_not_stateless.py</summary>

```python
"""M11 spike: swarm.code_extra_tools returns the module-level ``acp_chat``
singleton without marking it stateless.

Uses real repo code (build_code_extra_tools, build_image_gen_tools) and real
openjiuwen AbilityManager / Runner.resource_mgr, mimicking
openjiuwen/harness/factory.py:616 (``agent.ability_manager.add_ability(tool.card, tool)``)
for two code-profile members sharing one process.

Run from repo root:
  PYTHONPATH=. .venv/bin/python <this file>
Exit code 1 + FAIL lines when the bug reproduces.
"""
import os
import sys
from types import SimpleNamespace
import tempfile

_tmp = tempfile.mkdtemp(prefix="M11_", dir=os.environ.get("SPIKE_TMP") or None)
os.environ.setdefault("JIUWENSWARM_DATA_DIR", _tmp)

from openjiuwen.core.runner import Runner
from openjiuwen.core.single_agent.ability_manager import AbilityManager

from jiuwenswarm.agents.swarm.providers import tools as swarm_tools


def run_case(label, build):
    tools_a = build()
    tools_b = build()
    assert tools_a and tools_b, f"{label}: builder returned no tools"
    tool_a, tool_b = tools_a[0], tools_b[0]
    same = tool_a is tool_b
    am_a = AbilityManager(owner_id="member_a")
    am_b = AbilityManager(owner_id="member_b")
    am_a.add_ability(tool_a.card, tool_a)
    id_a_after_a = tool_a.card.id
    am_b.add_ability(tool_b.card, tool_b)
    id_a_after_b = am_a._tools[tool_a.card.name].id  # card member_a will execute with
    print(f"[{label}] same instance={same} stateless={tool_a.card.stateless} "
          f"member_a card.id: after A add={id_a_after_a!r}, after B add={id_a_after_b!r}")
    # member_b finishes its round first and tears down its tools
    am_b.teardown_tools()
    resolved = Runner.resource_mgr.get_tool(id_a_after_b)
    ok = resolved is not None and id_a_after_b == id_a_after_a
    print(f"[{label}] after member_b teardown, member_a lookup "
          f"get_tool({id_a_after_b!r}) -> {'present' if resolved is not None else 'None'}")
    am_a.teardown_tools()
    return ok


def main():
    failed = False
    ok = run_case("acp_chat", lambda: swarm_tools.build_code_extra_tools({"acp_enabled": True}, None))
    print(("OK  " if ok else "FAIL") + " acp_chat survives a sibling member's teardown")
    failed |= not ok
    os.environ["IMAGE_GEN_API_KEY"] = "dummy-for-control"  # builder gates on this env
    ok = run_case("generate_image(control)", lambda: swarm_tools._build_image_gen_tools(SimpleNamespace(config={})))
    print(("OK  " if ok else "FAIL") + " generate_image survives a sibling member's teardown")
    failed |= not ok
    sys.exit(1 if failed else 0)


if __name__ == "__main__":
    main()
```

</details>

#### 实际输出

在 develop `ff079ac0e` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![M11 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M11-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `ff079ac0e`

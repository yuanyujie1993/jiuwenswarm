### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 Agent Core harness

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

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

#### 最小复现脚本

在仓库根目录保存为 `N2-02_user-todos-separator-line-loses-data.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N2-02_user-todos-separator-line-loses-data.py
```

<details><summary>N2-02_user-todos-separator-line-loses-data.py</summary>

```python
"""N2-02: user_todos stores items as ``---`` frontmatter blocks without escaping, so a
description containing a ``---`` line (or a title with a newline) is cut on read and the
loss is persisted by the next write.

Run from the tree root:
  JIUWENSWARM_DATA_DIR=$(mktemp -d) PYTHONPATH=. python <this file>
"""
import asyncio
import sys
import tempfile

from jiuwenswarm.agents.harness.common.tools import user_todo_tool as todo

P = todo.UserTodosParams
DESCRIPTION = "Agenda\n---\nItem 1: budget review\n---\nBring the Q4 numbers"
TITLE = "Weekly sync\nroom 3"


async def main() -> int:
    todo.set_global_workspace_dir(tempfile.mkdtemp())
    created = await todo._handle_user_todos(
        P(action="create", channel_id="web", title="Weekly sync", description=DESCRIPTION)
    )
    first_id = created["todo"]["id"]
    # Any later write re-serializes the parsed (already truncated) list.
    await todo._handle_user_todos(P(action="create", channel_id="web", title="Call Alice"))
    got = await todo._handle_user_todos(P(action="get", channel_id="web", todo_id=first_id))
    stored = got["todo"]["description"]
    print("stored description:", repr(stored))

    await todo._handle_user_todos(P(action="create", channel_id="title", title=TITLE))
    listed = await todo._handle_user_todos(P(action="list", channel_id="title"))
    stored_title = listed["todos"][0]["title"] if listed["todos"] else None
    print("stored title:", repr(stored_title))

    failed = False
    if stored != DESCRIPTION:
        print("FAIL: description containing a '---' line was truncated and the loss persisted")
        failed = True
    else:
        print("OK: description round-trips")
    if stored_title != TITLE:
        print("FAIL: multi-line title was truncated on read")
        failed = True
    else:
        print("OK: title round-trips")
    return 1 if failed else 0


if __name__ == "__main__":
    sys.exit(asyncio.run(main()))
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N2-02 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-02-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

> 行号对应 develop `96e734d91`。

### 现象

用户让助手记一条待办，描述里带 Markdown 分隔线（`---`，会议议程、模板常见）时，`get`/`list` 读回的描述只剩第一个 `---` 之前的内容；同一频道之后任何一次 create/update/delete 都会用截断后的列表重写文件，剩余内容永久丢失。标题含换行时同样只保留第一行。

### 触发条件

个人版/企业版 Work 会话中使用内置工具 `user_todos`（`action=create|update`），`description` 中某一行恰为 `---`（可带尾随空白），或 `title` 含换行。

### 根因

`jiuwenswarm/agents/harness/common/tools/user_todo_tool.py:163-179` `_serialize_todo_item` 把 `title` 原样写进 frontmatter 行、把 `description` 原样写在 `---` 块之后，不做任何转义；`_parse_todos_file`（:127-160）用

```python
r'^---\s*\n(.*?)\n---\s*\n(.*?)(?=^---\s*\n|\Z)'   # MULTILINE | DOTALL
```

切分条目：正文在遇到下一行 `---` 时就结束，于是描述中的 `---` 被当作下一条目的 frontmatter 起点；那段“frontmatter”没有 `id` 被丢弃。标题中的换行使 `title:` 行被拆开，第二行若不含 `:` 直接丢弃（若形如 `status: x` 还会被当作字段解析）。所有写操作都是“解析 → 修改 → `_write_todos_file` 全量重写”，因此截断被持久化。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N2-02 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-02-bug.png)

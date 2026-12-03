> 行号对应 develop `9186c085c`。

### 现象

一个群聊成员在同一次 invocation 里处理多条群消息（排队的 follow-up 批次、steering 插入的新消息，或 `bind_consumed_group_turn` 主动拆出的多条组织消息）时，前一条消息留下的标志会作用到后一条：
- **`_delegated`**：专家团代理对消息 1 调用 `run_team` 并被接受。同一 invocation 里又消费了消息 2（例如一个与任务无关的简单问题），代理用 `group_send_message` 回答时被拒，模型看到的错误是 “Your expert team is working on this request … Do not post an acknowledgement. End your turn.”。消息 2 得不到回复。
- **`_organization_decision`**：Owner 已用 `group_send_message` / `run_team` / `ask_user` 决定了多团队消息 “one”，随后在同一 invocation 里接手多团队消息 “two”，用纯文本回答。`_deliver_pending_owner_answer` 因标志已置位直接返回，回答没有发出。invocation 结束时 `after_invoke` 把 “two” 的路由标为 `failed`（`owner_turn_ended_without_reply`）。

### 触发条件

- 群聊（`conversation_mode == "group_chat"`）中，同一成员在一次 invocation 内消费了两条及以上的群消息。openjiuwen 对每条 steering / follow-up 输入都会触发 `ON_USER_MESSAGE`，但不会再次触发 `BEFORE_INVOKE`（`openjiuwen/core/single_agent/rail/base.py:637-640`）。
- 多条组织消息同批到达时，`bind_consumed_group_turn`（`group_turn.py:295-302`）会主动把后续消息放回 steering 队列，让它们在**同一 invocation** 中依次处理。所以第二种情形是设计内的常规路径，不只是边角情况。
- 第一条消息里成功调用了 `run_team`（被接受且未直接发群），或者成功调用了 `group_send_message` / `ask_user` / `run_team`。

### 根因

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

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![M05 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M05-bug.png)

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

#### 最小复现脚本

在仓库根目录保存为 `M05_policy_flags_per_message.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python M05_policy_flags_per_message.py
```

<details><summary>M05_policy_flags_per_message.py</summary>

```python
"""M05 spike: GroupTaskPolicyRail._delegated / _organization_decision are reset only in
before_invoke, so a later group message consumed in the same invocation (steering /
follow-up batch -> ON_USER_MESSAGE, same BEFORE_INVOKE) inherits them.

Drives the real GroupTaskPolicyRail hooks (after_tool_call, before_tool_call,
after_model_call, after_invoke) and the real group_route store on a temp group dir.
Stubs: read_group (in-memory group), get_team_backend, GroupExecutions/GroupQuestions
reads, publish, org reply-block helpers. The switch to the next consumed message is
simulated by replacing ctx.extra[TURN_KEY], which is what bind_consumed_group_turn
(group_turn.py:248-) does from on_user_message.
Run from repo root:
  PYTHONPATH=. .venv/bin/python <this file>
"""
import asyncio
import os
import sys
import tempfile
from pathlib import Path
from types import SimpleNamespace
from unittest.mock import AsyncMock

tmp = Path(tempfile.mkdtemp(prefix="M05-", dir=os.environ.get("SPIKE_TMP")))
os.environ["JIUWENSWARM_DATA_DIR"] = str(tmp)
os.environ["HOME"] = str(tmp)

from openjiuwen.core.foundation.tool import ToolOutput  # noqa: E402

from jiuwenswarm.agents.swarm import group_execution as policy, group_route as route, group_turn  # noqa: E402
from jiuwenswarm.agents.swarm import group_org_bootstrap as bootstrap  # noqa: E402
from jiuwenswarm.server.runtime import group_service  # noqa: E402
import jiuwenswarm.server.runtime.group_questions as gq  # noqa: E402

SESSION = "web_group"
GROUP = {"team_name": "outer-team", "status": "active", "members": [
    {"kind": "agent_group", "id": "biz", "member_name": "business"},
    {"kind": "agent_group", "id": "ins", "member_name": "insight"},
]}
group_service.read_group = lambda _gid: GROUP
group_service._save = lambda _state: None
group_service.group_path = lambda _gid: tmp / "group.json"
policy.read_group = lambda _gid: GROUP
route.publish = AsyncMock()
bootstrap.group_reply_block_reason = lambda *a, **k: None
bootstrap.triggering_plan_id = AsyncMock(return_value=None)
policy.GroupExecutions = lambda _sid: SimpleNamespace(active=lambda _m: None)
gq.GroupQuestions = lambda _sid: SimpleNamespace(pending=lambda _m: [], read=lambda: {})

posted = SimpleNamespace(model_dump=lambda mode="json": {"message": {"message_id": "public-reply"}})
backend = SimpleNamespace(member_name="business", team_name="outer-team", conversation_mode="group_chat",
                          is_leader=False, append_group_message=AsyncMock(return_value=posted))
policy.get_team_backend = lambda _ctx: backend
context = SimpleNamespace(session_id=SESSION, member_name="business")


def call(name, args):
    return SimpleNamespace(id="c1", name=name, arguments=args)



async def consume(rail, ctx, turn):
    """Consume the next message through the real on_user_message hook; binding is stubbed to `turn`."""
    async def bind(c, *_a, **_k):
        c.extra[group_turn.TURN_KEY] = turn
    group_turn.bind_consumed_group_turn = bind
    ctx.inputs = SimpleNamespace(parts=["next message"], source="steering")
    await rail.on_user_message(ctx)

failures = []


async def delegated_case():
    rail = policy.GroupTaskPolicyRail(context)
    rail._organization_decision = False  # as before_invoke does
    ctx = SimpleNamespace(extra={group_turn.TURN_KEY: group_turn.GroupTurn(SESSION, "business", None, "direct")})
    # Message 1: the proxy hands the request to its private team.
    ctx.inputs = SimpleNamespace(tool_name="run_team", tool_result=ToolOutput(
        success=True, data={"execution_id": "e1", "accepted": True, "posted_to_group": False}))
    await rail.after_tool_call(ctx)
    # Message 2 (steered into the same invocation): an unrelated direct question.
    await consume(rail, ctx, group_turn.GroupTurn(SESSION, "business", None, "direct"))
    ctx.inputs = SimpleNamespace(tool_name="group_send_message", tool_call=call(
        "group_send_message", {"content": "2 + 2 = 4"}), tool_result=None)
    await rail.before_tool_call(ctx)
    rejected = ctx.extra.get("_skip_tool")
    print("[delegated] reply to 2nd message rejected =", bool(rejected),
          "| error =", (ctx.inputs.tool_result or {}).get("error", "")[:60])
    fresh = policy.GroupTaskPolicyRail(context)
    ctx2 = SimpleNamespace(extra={group_turn.TURN_KEY: group_turn.GroupTurn(SESSION, "business", None, "direct")},
                           inputs=SimpleNamespace(tool_name="group_send_message", tool_call=call(
                               "group_send_message", {"content": "2 + 2 = 4"}), tool_result=None))
    await fresh.before_tool_call(ctx2)
    print("[delegated] control (fresh invocation) rejected =", bool(ctx2.extra.get("_skip_tool")))
    if rejected and not ctx2.extra.get("_skip_tool"):
        failures.append("delegated")


async def decision_case():
    for key, body in (("one", "hello"), ("two", "现在几点了？")):
        await route.record_candidate(SESSION, mentions=["business", "insight"], body=body, plan_id=key)
    rail = policy.GroupTaskPolicyRail(context)
    rail._delegated = rail._organization_decision = False  # as before_invoke does
    ctx = SimpleNamespace(extra={group_turn.TURN_KEY: group_turn.GroupTurn(SESSION, "business", "one", "organization")},
                          exception=None)
    # Message "one": Owner answers explicitly with group_send_message final_chat.
    await route.ordinary_reply(SimpleNamespace(backend=backend, context=context),
                               {"organization_reply": "final_chat", "content": "Hello"}, "one",
                               AsyncMock(return_value=ToolOutput(success=True, data={})))
    ctx.inputs = SimpleNamespace(tool_name="group_send_message", tool_result=ToolOutput(success=True, data={}))
    await rail.after_tool_call(ctx)
    backend.append_group_message.reset_mock()
    # Message "two" consumed in the same invocation: Owner answers in plain text.
    await consume(rail, ctx, group_turn.GroupTurn(SESSION, "business", "two", "organization"))
    ctx.inputs = SimpleNamespace(response=SimpleNamespace(content="现在是下午三点。", tool_calls=None))
    await rail.after_model_call(ctx)
    sent = backend.append_group_message.await_count
    await rail.after_invoke(ctx)
    status = route.candidate(SESSION, "two")["status"]
    err = route.routes(SESSION)["two"].get("error")
    print(f"[decision] plain answer to 'two' posted={sent} | route 'two' after invoke = {status} ({err})")
    # Control: same plain answer as the first message of a fresh invocation.
    await route.record_candidate(SESSION, mentions=["business", "insight"], body="现在几点了？", plan_id="three")
    fresh = policy.GroupTaskPolicyRail(context)
    fresh._delegated = fresh._organization_decision = False
    ctx3 = SimpleNamespace(extra={group_turn.TURN_KEY: group_turn.GroupTurn(SESSION, "business", "three", "organization")},
                           exception=None,
                           inputs=SimpleNamespace(response=SimpleNamespace(content="现在是下午三点。", tool_calls=None)))
    await fresh.after_model_call(ctx3)
    print("[decision] control (fresh invocation) route 'three' =", route.candidate(SESSION, "three")["status"])
    if sent == 0 and status == "failed" and route.candidate(SESSION, "three")["status"] == "completed":
        failures.append("organization_decision")


async def main():
    await delegated_case()
    await decision_case()
    if failures:
        print("FAIL flags leaked to the next consumed message:", ", ".join(failures))
        sys.exit(1)
    print("OK")


asyncio.run(main())
```

</details>

#### 实际输出

在 develop `ff079ac0e` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![M05 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M05-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `ff079ac0e`

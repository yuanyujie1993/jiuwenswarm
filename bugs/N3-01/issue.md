### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 多session

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

> 行号对应 develop `96e734d91`。

#### 现象

一次流式对话（CHAT_STREAM）在模型事件产出速度快于前端/传输消费速度、64 条有界缓冲区已满时，客户端断开（WebSocket 掉线、页面关闭、请求方 `aclose()`）。之后同一会话的所有新对话都排在一个永远不会结束的任务后面，不再开始执行；用户点“停止”也无效（`cancel_execution` 匹配 0 条），只能等会话被关闭/重建。

#### 触发条件

1. 任意走 `RuntimeSessionCoordinator.run_stream` 的调度型流式工作（CHAT_STREAM / CHAT_UNARY 等，进入会话 work lane）。
2. producer 产出速度高于消费方，`asyncio.Queue(stream_buffer_size=64)` 被填满，producer 阻塞在 `await queue.put(item)`。
3. 消费方在未读完时关闭流（断开连接）。

#### 根因

`jiuwenswarm/runtime/session/coordinator.py`（96e734d91）`_run_stream`：

消费方 `finally`（约 :914-925）在非正常结束时调用 `cancel_execution`，取消阻塞在 `queue.put(item)` 上的 producer。producer 进入 `except CancelledError`（:857-862）标记 CANCELLED 后 `raise`，随后 `finally`（:885-891）：

```python
                if terminal_item is not None:
                    await queue.put(terminal_item)
```

此时队列仍是满的，且消费方已经离开、不会再 `get()`，于是 producer 永远挂在这次 `put` 上。该 producer（经 `SessionWorkScheduler.submit_and_wait`）就是会话 lane 的 `current_task`，lane 再也不会调度下一个工作。由于 handle 已被标记为终态（CANCELLED），后续用户“停止”调用 `cancel_execution(active_only=True)` 匹配不到它，无法解救。注释“终止标记不能因缓冲区满而丢弃，否则消费方会永远等待”只考虑了消费方仍在读的情况。

#### 最小复现脚本

在仓库根目录保存为 `N3-01_stream_close_on_full_buffer_wedges_lane.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N3-01_stream_close_on_full_buffer_wedges_lane.py
```

<details><summary>N3-01_stream_close_on_full_buffer_wedges_lane.py</summary>

```python
"""N3-01: a run_stream consumer that closes while the bounded stream buffer is
full leaves the cancelled producer blocked forever on
`await queue.put(terminal_item)` (coordinator.py _run_stream.produce finally).
The producer is the session's chat-lane current task, so every later
CHAT_STREAM in that session never starts.

Real RuntimeSessionCoordinator / SessionWorkScheduler; only the server-side
lifecycle admission guard is patched out. Exit 1 when the bug reproduces.
"""
import asyncio
import os
import sys
from unittest import mock

from jiuwenswarm.runtime.session.coordinator import RuntimeSessionCoordinator
from jiuwenswarm.runtime.session.model import SessionWorkKind


async def main() -> int:
    coord = RuntimeSessionCoordinator(cancel_timeout=0.5, stream_buffer_size=4)
    await coord.register_session("s1", "web")

    async def fast_stream():
        i = 0
        while True:
            i += 1
            yield i  # model events arrive faster than the transport drains them

    s1 = coord.run_stream("s1", "r1", SessionWorkKind.CHAT_STREAM, fast_stream)
    await s1.__anext__()
    await asyncio.sleep(0.05)  # producer fills the 4-slot buffer and blocks on put
    await s1.aclose()  # client disconnects
    h1 = coord.snapshot_session("s1").executions[0]
    print(f"INFO first execution state after close: {h1.state.value}")

    async def second():
        yield "second-turn-output"

    s2 = coord.run_stream("s1", "r2", SessionWorkKind.CHAT_STREAM, second)
    failed = False
    try:
        out = await asyncio.wait_for(s2.__anext__(), timeout=3)
        print(f"OK   next turn in the same session ran: {out!r}")
    except asyncio.TimeoutError:
        failed = True
        print("FAIL next CHAT_STREAM in the same session never started within 3s (lane wedged)")
    lane = coord._scheduler._lanes.get("s1")
    current = getattr(lane, "current_task", None) if lane else None
    if current is not None and not current.done():
        failed = True
        print(f"FAIL lane current task still pending: {current.get_coro().__qualname__}")
    return 1 if failed else 0


async def runner() -> int:
    return await asyncio.wait_for(main(), 20)


with mock.patch("jiuwenswarm.server.runtime.session.lifecycle.guard", lambda sid: None):
    loop = asyncio.new_event_loop()
    code = loop.run_until_complete(runner())
    sys.stdout.flush()
    # Do not let loop shutdown wait on the wedged producer task.
    os._exit(code)
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N3-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-01-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

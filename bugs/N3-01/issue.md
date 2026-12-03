> 行号对应 develop `96e734d91`。

### 现象

一次流式对话（CHAT_STREAM）在模型事件产出速度快于前端/传输消费速度、64 条有界缓冲区已满时，客户端断开（WebSocket 掉线、页面关闭、请求方 `aclose()`）。之后同一会话的所有新对话都排在一个永远不会结束的任务后面，不再开始执行；用户点“停止”也无效（`cancel_execution` 匹配 0 条），只能等会话被关闭/重建。

### 触发条件

1. 任意走 `RuntimeSessionCoordinator.run_stream` 的调度型流式工作（CHAT_STREAM / CHAT_UNARY 等，进入会话 work lane）。
2. producer 产出速度高于消费方，`asyncio.Queue(stream_buffer_size=64)` 被填满，producer 阻塞在 `await queue.put(item)`。
3. 消费方在未读完时关闭流（断开连接）。

### 根因

`jiuwenswarm/runtime/session/coordinator.py`（96e734d91）`_run_stream`：

消费方 `finally`（约 :914-925）在非正常结束时调用 `cancel_execution`，取消阻塞在 `queue.put(item)` 上的 producer。producer 进入 `except CancelledError`（:857-862）标记 CANCELLED 后 `raise`，随后 `finally`（:885-891）：

```python
                if terminal_item is not None:
                    await queue.put(terminal_item)
```

此时队列仍是满的，且消费方已经离开、不会再 `get()`，于是 producer 永远挂在这次 `put` 上。该 producer（经 `SessionWorkScheduler.submit_and_wait`）就是会话 lane 的 `current_task`，lane 再也不会调度下一个工作。由于 handle 已被标记为终态（CANCELLED），后续用户“停止”调用 `cancel_execution(active_only=True)` 匹配不到它，无法解救。注释“终止标记不能因缓冲区满而丢弃，否则消费方会永远等待”只考虑了消费方仍在读的情况。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N3-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-01-bug.png)

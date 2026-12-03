> 行号对应 develop `9186c085c`。

### 现象

同一个专家团队的私有会话 `group-run-<key>` 上排着三个任务：A 正在运行，B 和 C 是依次排队的续跑（`action=continue`）。用户取消 B 后，C 立即开始执行，不再等 A 结束。A 和 C 同时驱动同一个私有团队会话，结果互相干扰：
- C 把会话的 stream task、`_results[team_key]`、`_private_runs[team_key]` 换成了自己的。A 的 leader 调 `complete_team_run` 时，`execution_id` 与 `_private_runs` 中 C 的记录不一致，提交被拒。
- A 结束时 `finally` 弹掉 `_results[team_key]` / `_private_runs[team_key]`，并对共享会话执行 `pause_agent_team`。C 随后无法提交结果（"not awaiting a result"），运行被暂停或判为失败。

### 触发条件

1. 群聊中的专家团队代理接到一个任务 A，A 完成后对它连续发起两次续跑；或者 A 仍在运行时，又有续跑 B、C 排进同一私有会话。只要 A 还在运行，B 和 C 都会排队（`phase=waiting_for_team`）。
2. 在 A 运行期间，用 `run_team action=cancel execution_id=<B>` 取消 B（`_adjust` 的 waiting 分支）。
3. C 立即启动，与 A 并发。

### 根因

排队靠“等待前一个 worker”实现：`group_chat.py:721-748` 中 C 的 `after` 是 B 的 worker（`_session_tails[child_session]`），B 的 `after` 才是 A。

取消 B 时（`group_chat.py:855-861`），直接取消 B 的 worker：

```python
if waiting:
    # Not started yet: the private session keeps serving the run ahead of it.
    worker.cancel()
    await asyncio.wait({worker})
```

C 的 `_execute_background`（`group_chat.py:918-927`）只等自己的直接前驱：

```python
if after is not None:
    await asyncio.wait({after})          # B 被取消即返回，A 仍在运行
    async with group_lock(f"group-adjust-{execution['private_team_key']}"):
        manager.register_stream_task(child_session, asyncio.current_task())
        ...
await self._run(key, task, execution=execution, query=query)
```

B 被取消后 `asyncio.wait({B})` 立即返回。C 在锁内既不检查会话上是否还有未结束的 stream task（此时仍是 A），也不改去等 B 的前驱，就覆盖注册并进入 `_run`。`_run`（`:1045`、`:1073`、`:1269-1271`）以 `team_key` 为键写入和清理 `_private_runs` / `_results`，并在结束时暂停共享会话，所以 A 和 C 互相覆盖、互相清理。

代码注释 "the private session keeps serving the run ahead of it" 只考虑了 B 自身，没有考虑排在 B 后面的 C。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![M01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M01-bug.png)

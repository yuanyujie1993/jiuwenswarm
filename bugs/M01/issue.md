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

同一个专家团队的私有会话 `group-run-<key>` 上排着三个任务：A 正在运行，B 和 C 是依次排队的续跑（`action=continue`）。用户取消 B 后，C 立即开始执行，不再等 A 结束。A 和 C 同时驱动同一个私有团队会话，结果互相干扰：
- C 把会话的 stream task、`_results[team_key]`、`_private_runs[team_key]` 换成了自己的。A 的 leader 调 `complete_team_run` 时，`execution_id` 与 `_private_runs` 中 C 的记录不一致，提交被拒。
- A 结束时 `finally` 弹掉 `_results[team_key]` / `_private_runs[team_key]`，并对共享会话执行 `pause_agent_team`。C 随后无法提交结果（"not awaiting a result"），运行被暂停或判为失败。

#### 触发条件

1. 群聊中的专家团队代理接到一个任务 A，A 完成后对它连续发起两次续跑；或者 A 仍在运行时，又有续跑 B、C 排进同一私有会话。只要 A 还在运行，B 和 C 都会排队（`phase=waiting_for_team`）。
2. 在 A 运行期间，用 `run_team action=cancel execution_id=<B>` 取消 B（`_adjust` 的 waiting 分支）。
3. C 立即启动，与 A 并发。

#### 根因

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

#### 最小复现脚本

在仓库根目录保存为 `M01_cancel_queued_continuation.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python M01_cancel_queued_continuation.py
```

<details><summary>M01_cancel_queued_continuation.py</summary>

```python
"""M01 spike: cancelling a queued continuation B releases the continuation C behind it
while the earlier run A still owns the same private session.

Drives the real RunTeam._execute_background (A/B/C workers) and the real RunTeam._adjust
(cancel path). Only external pieces are stubbed: the execution store, the team manager,
read_group, and RunTeam._run (the actual private-team run, replaced by a blocking stub).
Run from repo root:
  PYTHONPATH=. .venv/bin/python <this file>
"""
import asyncio
import os
import sys
import tempfile
import types

tmp = tempfile.mkdtemp(prefix="M01-", dir=os.environ.get("SPIKE_TMP"))
os.environ["JIUWENSWARM_DATA_DIR"] = tmp
os.environ["HOME"] = tmp

from jiuwenswarm.agents.swarm import group_chat as gc  # noqa: E402
import jiuwenswarm.server.runtime.group_execution as ge  # noqa: E402
import jiuwenswarm.server.runtime.group_service as gs  # noqa: E402
import jiuwenswarm.agents.harness.team as team_pkg  # noqa: E402

TEAM_KEY = "k" * 40
CHILD = f"group-run-{TEAM_KEY[:32]}"
RECORDS = {}


class FakeStore:
    def __init__(self, session_id):
        pass

    def get(self, execution_id):
        if execution_id not in RECORDS:
            raise ValueError("execution not found")
        return dict(RECORDS[execution_id])

    async def update(self, execution_id, **fields):
        RECORDS[execution_id].update(fields)
        return dict(RECORDS[execution_id])


class FakeManager:
    def __init__(self):
        self.streams = {}

    def register_stream_task(self, session, task):
        self.streams[session] = task

    def get_stream_task(self, session):
        return self.streams.get(session)

    def pop_stream_task(self, session):
        return self.streams.pop(session, None)

    async def stop_session_runtime(self, session, reason=""):
        raise AssertionError("not expected on the waiting-cancel path")


manager = FakeManager()
ge.GroupExecutions = FakeStore
gs.read_group = lambda gid: {"status": "active"}
team_pkg.get_team_manager = lambda channel_id: manager

events = []


async def fake_run(self, key, task, *, execution=None, query=None):
    events.append(f"start {execution['execution_id']}")
    await gate[execution["execution_id"]].wait()
    events.append(f"end {execution['execution_id']}")


gc.RunTeam._run = fake_run
gate = {}


def record(eid):
    RECORDS[eid] = {
        "execution_id": eid, "member_name": "expert", "status": "running", "phase": "executing",
        "team_session_id": CHILD, "private_team_key": TEAM_KEY, "execution_kind": "team",
        "adjustments": [],
    }
    gate[eid] = asyncio.Event()
    return RECORDS[eid]


async def main():
    tool = object.__new__(gc.RunTeam)
    tool.context = types.SimpleNamespace(session_id="spike-group", channel_id="web")
    tool.backend = types.SimpleNamespace(member_name="expert")

    # Schedule exactly as RunTeam.invoke does (group_chat.py:721-748).
    workers = {}
    pred = None
    for eid in ("A", "B", "C"):
        exe = record(eid)
        w = asyncio.create_task(tool._execute_background(eid, "task", exe, manager, after=pred))
        gc._execution_workers[eid] = w
        gc._session_tails[CHILD] = w
        if pred is None:
            manager.register_stream_task(CHILD, w)
        else:
            gc._waiting_runs.add(eid)
            RECORDS[eid]["phase"] = "waiting_for_team"
        workers[eid] = pred = w
    for _ in range(20):
        await asyncio.sleep(0)
    print("before cancel:", events, "stream owner =", [k for k, v in workers.items() if manager.get_stream_task(CHILD) is v])

    out = await tool._adjust({"action": "cancel", "execution_id": "B"})
    print("cancel B ->", out.success, RECORDS["B"]["status"])
    for _ in range(50):
        await asyncio.sleep(0)
    await asyncio.sleep(0.2)
    owner = [k for k, v in workers.items() if manager.get_stream_task(CHILD) is v]
    print("after cancel:", events, "A done =", workers["A"].done(), "stream owner =", owner)

    bad = "start C" in events and not workers["A"].done()
    # Let A finish: its finally does not pop C's stream registration, but C now overlapped A.
    gate["A"].set()
    await asyncio.sleep(0.05)
    gate["C"].set()
    await asyncio.gather(*workers.values(), return_exceptions=True)
    if bad:
        print(f"FAIL C started on {CHILD} while A was still running; stream task re-registered to {owner}")
        sys.exit(1)
    print("OK C waited for A")


asyncio.run(main())
```

</details>

#### 实际输出

在 develop `ff079ac0e` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![M01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/M01-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `ff079ac0e`

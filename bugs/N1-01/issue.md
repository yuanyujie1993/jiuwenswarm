### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 编排与分发

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

> 行号对应 develop `96e734d91`。

#### 现象

`org.expert_teams.add` 在 AgentServer 事件循环线程上直接做会话元数据的磁盘读写。写入使用 `sync_write=True`，会等待元数据写队列落盘。磁盘慢或队列积压时，同一进程的其它会话流式输出、心跳和 RPC 都会被卡住。

#### 触发条件

个人版或企业版的 Web 组织模式，在团队会话里用"批量添加专家团"选择器提交一次（`org.expert_teams.add`）。

#### 根因

`jiuwenswarm/server/runtime/expert_team_batch.py` 的协程里直接调用同步 I/O：
- `_add_expert_teams_in_session`：`metadata = get_session_metadata(session_id, cache_bust=True) or {}`（绕过缓存读盘），并且是在持有 `manager.get_startup_lock(session_id)` 时调用。
- `_prepare_owner`：`update_session_metadata(..., sync_write=True)`，还有 `persist_session_team_dispatch_mode` / `persist_session_team_bootstrap_mode` / `persist_session_swarmflow_config`，三者都会做读-改-写元数据。

同一文件里其它地方（`resolve_agent_group_display_identity`、`save_organization_team_identity`、`load_organization_team_identity`）都已经用 `asyncio.to_thread`，只有这几处遗漏。

#### 最小复现脚本

在仓库根目录保存为 `N1-01_expert-batch-blocks-event-loop.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N1-01_expert-batch-blocks-event-loop.py
```

<details><summary>N1-01_expert-batch-blocks-event-loop.py</summary>

```python
"""N1-01 spike: org.expert_teams.add performs synchronous session-metadata disk I/O on the event loop.

Run from the repo root:
  JIUWENSWARM_DATA_DIR=$(mktemp -d) PYTHONPATH=. python <this file>
Exit 1 when the bug reproduces.
"""
import asyncio
import sys
import threading
from types import SimpleNamespace

from jiuwenswarm.server.runtime import expert_team_batch as batch
from jiuwenswarm.server.runtime.session import session_metadata

calls = []
real_get = session_metadata.get_session_metadata


def traced_get(session_id, *args, **kwargs):
    try:
        asyncio.get_running_loop()
        on_loop = True
    except RuntimeError:
        on_loop = False
    calls.append(("get_session_metadata", threading.current_thread().name, on_loop))
    return real_get(session_id, *args, **kwargs)


# expert_team_batch imported the function by name; trace that binding.
batch.get_session_metadata = traced_get


class _Manager:
    def get_startup_lock(self, _sid):
        return asyncio.Lock()


import jiuwenswarm.agents.harness.team as team_pkg  # noqa: E402
import jiuwenswarm.agents.harness.team.expert_org.wiring as wiring  # noqa: E402
import jiuwenswarm.server.runtime.team_organization_history as org_history  # noqa: E402

team_pkg.get_team_manager = lambda _channel: _Manager()
wiring.register_expert_adapter_installer = lambda: SimpleNamespace(organization_runtime_manager=None)
org_history.organization_enabled = lambda: True

request = SimpleNamespace(
    session_id="sess_spike_n1_01", channel_id="web", request_id="r1", user_id="",
    metadata={}, params={"agent_group_names": ["writer"]},
)


async def main() -> int:
    try:
        await batch.add_expert_teams(request)
    except ValueError as exc:  # non-team session: rejected after the metadata read
        print(f"INFO add_expert_teams raised: {exc}")
    blocking = [c for c in calls if c[2]]
    if blocking:
        for name, thread, _ in blocking:
            print(f"FAIL {name} ran synchronously on the event-loop thread ({thread})")
        return 1
    if not calls:
        print("FAIL spike did not reach get_session_metadata (stubs out of date)")
        return 2
    print("OK session metadata I/O is offloaded from the event loop")
    return 0


sys.exit(asyncio.run(main()))
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N1-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N1-01-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

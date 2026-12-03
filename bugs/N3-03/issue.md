### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 自演进

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

> 行号对应 develop `96e734d91`。

#### 现象

开启技能包经验沉淀（`symphony.orchestration.experience.enabled`）后，每次 Symphony 捕获到的执行都会在 AgentServer 事件循环上同步遍历并 sha256 每个成员技能目录下的所有文件，再带 fsync 写 JSON。成员技能带较大资源（模型、数据集）时，整个进程的其它会话流、心跳都会卡顿；复现脚本 中两个 100 MB 资源的技能造成约 0.3 s 停顿，与技能体积线性增长。

#### 触发条件

1. 设置面板开启 SkillPack 经验沉淀（默认关闭）。
2. 一次 Symphony 编排执行结束，证据中包含若干带资源文件的成员技能。

#### 根因

`jiuwenswarm/runtime/symphony/service.py`（96e734d91）`submit_evolution_and_notify` :762-775：

```python
                snapshot = member_snapshot(
                    skills_root,
                    list(evidence.graph.get("nodes", {})),
                    load_execution_disabled_skills(skills_dir=skills_root),
                )
                CandidateScopeStore(flow.store.root).record_trace(
                    trace_id, session_id, snapshot, trusted_session_user(session_id),
                )
```

`member_snapshot` 对每个成员 `rglob` + `read_bytes()` + sha256；`record_trace` 写 JSON 并 fsync；均在 async 函数中直接调用。同一文件 `_prepare_skillpack_candidates` 已经用 `asyncio.to_thread` 包装同一个 `member_snapshot`，此处不一致。:748-751 的 `annotate_member_types` 也在循环上做 `rglob`。

#### 最小复现脚本

在仓库根目录保存为 `N3-03_symphony_evidence_snapshot_blocks_loop.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束。脚本中 `record_trace` 一行检查的小 JSON 写入有意留在事件循环上，修复后这一行仍报 FAIL，其余检查通过：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N3-03_symphony_evidence_snapshot_blocks_loop.py
```

<details><summary>N3-03_symphony_evidence_snapshot_blocks_loop.py</summary>

```python
"""N3-03: submit_evolution_and_notify hashes every member-skill file and fsyncs
the trace record directly on the event loop thread.

Calls the real SwarmSymphonyService.submit_evolution_and_notify, the real
member_snapshot / CandidateScopeStore.record_trace. Only the Symphony runtime
(Core LLM flow) and config loading are stubbed.
Exit 1 when the bug reproduces.
"""
import asyncio
import os
import sys
import tempfile
import threading
import time
from pathlib import Path
from types import SimpleNamespace

import jiuwenswarm.runtime.symphony.service as svc_mod
from jiuwenswarm.runtime.symphony import skillpack_candidates as sc

tmp = Path(tempfile.mkdtemp())
skills = tmp / "skills"
flow_root = tmp / "flow"
flow_root.mkdir()
for name in ("alpha", "beta"):
    d = skills / name
    (d / "assets").mkdir(parents=True)
    (d / "SKILL.md").write_text(f"---\nname: {name}\ndescription: demo {name}\n---\nbody\n")
    with open(d / "assets" / "data.bin", "wb") as f:  # skills often ship models/datasets
        f.write(os.urandom(1 << 20) * 100)

cfg = SimpleNamespace(
    orchestration=SimpleNamespace(experience_enabled=True),
    capability=SimpleNamespace(sources=[SimpleNamespace(type="skill", root=str(skills))]),
)
svc_mod.load_symphony_config = lambda *a, **k: cfg
svc_mod.load_execution_disabled_skills = lambda **k: []
svc_mod.trusted_session_user = lambda sid: ""

# Record which thread runs the real file-hashing / fsync work.
calls: list[tuple[str, bool]] = []
_real_snapshot = svc_mod.member_snapshot
_real_record = sc.CandidateScopeStore.record_trace


def spy_snapshot(*a, **k):
    calls.append(("member_snapshot", threading.current_thread() is threading.main_thread()))
    return _real_snapshot(*a, **k)


def spy_record(self, *a, **k):
    calls.append(("record_trace", threading.current_thread() is threading.main_thread()))
    return _real_record(self, *a, **k)


svc_mod.member_snapshot = spy_snapshot
sc.CandidateScopeStore.record_trace = spy_record

evidence = SimpleNamespace(graph={"nodes": {"alpha": {}, "beta": {}}})


class FakeRuntime:
    async def submit_evolution(self, *a, **k):
        return None

    flow = SimpleNamespace(enabled=False, store=SimpleNamespace(root=flow_root, find_evidence=lambda tid: evidence))


async def main() -> int:
    service = svc_mod.SwarmSymphonyService()
    service._runtime_for = lambda config, **k: FakeRuntime()

    async def no_start(rt):
        return ()

    service._start_flow = no_start
    gaps: list[float] = []

    async def ticker():
        last = time.perf_counter()
        while True:
            await asyncio.sleep(0.01)
            now = time.perf_counter()
            gaps.append(now - last)
            last = now

    tick = asyncio.create_task(ticker())
    await asyncio.sleep(0.05)
    await service.submit_evolution_and_notify(
        None, {"trace_id": "tr1", "outcome": "partial"},
        session_id="s1", capture_mode="agent", channel_id=None,
    )
    await asyncio.sleep(0.05)
    tick.cancel()
    recorded = "tr1" in sc.CandidateScopeStore(flow_root).trace_ownership()
    print(f"INFO trace recorded={recorded}; max event-loop stall seen by 10ms ticker: {max(gaps):.3f}s")
    failed = False
    for name, on_loop in calls:
        if on_loop:
            failed = True
            print(f"FAIL {name} ran on the event-loop thread (blocks every other session/stream)")
        else:
            print(f"OK   {name} ran in a worker thread")
    if not calls:
        print("FAIL snapshot/record path not exercised")
        failed = True
    return 1 if failed else 0


sys.exit(asyncio.run(main()))
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N3-03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-03-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

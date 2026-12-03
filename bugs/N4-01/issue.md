### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 Gateway

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

> 行号对应 develop `96e734d91`。

#### 现象

两个 `rea.base.install`（或 `rea.setup.install` / `rea.enhanced.install`）请求几乎同时到达时（双击、两个浏览器标签页、同一 WS 读批次中的两帧），两个请求拿到同一个 `job_id`，但后台对这个 job 启动了两个 `_run_base_job`：`install_rea_base`（npm 下载/写配置/MCP 校验）在两个线程里对同一目录并发执行，两个 runner 交替改写同一 job 的进度与终态。

#### 触发条件

- 个人版 Web，REA 引导安装页。
- 两个同 kind 的安装 RPC 在第一个 runner 被调度执行之前都进入 `_create_job`。`web_connect` 对每个入站帧 `asyncio.create_task(self._handle_raw_message(...))`，同一读批次的两帧会在第一个 runner 之前就绪。

#### 根因

`jiuwenswarm/gateway/channel_manager/web/rea_setup_handlers.py`：

```python
## _create_job :365-386 — 去重分支返回已存在 job 的快照
        if active is not None:
            return dict(active)          # status 仍是 "queued"
## _start_job :999-1012
        payload = _create_job(kind=kind, steps=steps, plan=plan)
        if payload["status"] == "queued":   # 新建与去重两种情况都满足
            task = asyncio.create_task(runner(payload["job_id"]))
```

`_create_job` 把活跃 job（`queued`/`running`）当作去重依据，但 job 只有在 runner 首次执行 `_update_job(status="running")`（:670）之后才离开 `queued`。在这段时间里，去重分支返回的 payload 也是 `queued`，于是 `_start_job` 又为同一 `job_id` 起一个 runner。调用方无法区分“新建”与“复用”。

#### 最小复现脚本

在仓库根目录保存为 `N4-01_rea-install-double-run.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N4-01_rea-install-double-run.py
```

<details><summary>N4-01_rea-install-double-run.py</summary>

```python
"""N4-01: two concurrent rea.base.install RPCs start two install runners for one job.

_create_job dedupes on an active job of the same kind, but _start_job launches a
runner whenever the returned payload is still "queued" -- which is also true for
the dedup branch until the first runner has had a chance to run.
"""
import asyncio
import sys
import threading

from jiuwenswarm.gateway.channel_manager.web import rea_setup_handlers as mod

calls = []
calls_lock = threading.Lock()


def fake_install_rea_base(*, progress_callback=None, cancel_check=None):
    with calls_lock:
        calls.append(threading.get_ident())
    raise RuntimeError("stop after counting")  # runner marks the job failed


mod.install_rea_base = fake_install_rea_base


class FakeChannel:
    def __init__(self):
        self.handlers = {}
        self.responses = []

    def register_method(self, name, handler, **_):
        self.handlers[name] = handler

    async def send_response(self, ws, req_id, ok=True, payload=None, error=None, code=None):
        self.responses.append((req_id, ok, payload))


async def main() -> int:
    channel = FakeChannel()
    mod.register_rea_setup_handlers(channel)
    handler = channel.handlers["rea.base.install"]
    # web_connect spawns one task per inbound frame; two frames read in one burst.
    await asyncio.gather(
        asyncio.create_task(handler(None, "r1", {}, None)),
        asyncio.create_task(handler(None, "r2", {}, None)),
    )
    for _ in range(50):
        if not mod._JOB_TASKS:
            break
        await asyncio.sleep(0.02)
    job_ids = {payload["job_id"] for _, _, payload in channel.responses}
    print(f"responses={len(channel.responses)} distinct_job_ids={len(job_ids)} install_calls={len(calls)}")
    if len(job_ids) == 1 and len(calls) > 1:
        print(f"FAIL: one job {next(iter(job_ids))} ran install_rea_base {len(calls)} times concurrently")
        return 1
    print("OK: one job, one install runner")
    return 0


sys.exit(asyncio.run(main()))
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N4-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-01-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

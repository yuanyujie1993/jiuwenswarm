> 行号对应 develop `96e734d91`。

### 现象

两个 `rea.base.install`（或 `rea.setup.install` / `rea.enhanced.install`）请求几乎同时到达时（双击、两个浏览器标签页、同一 WS 读批次中的两帧），两个请求拿到同一个 `job_id`，但后台对这个 job 启动了两个 `_run_base_job`：`install_rea_base`（npm 下载/写配置/MCP 校验）在两个线程里对同一目录并发执行，两个 runner 交替改写同一 job 的进度与终态。

### 触发条件

- 个人版 Web，REA 引导安装页。
- 两个同 kind 的安装 RPC 在第一个 runner 被调度执行之前都进入 `_create_job`。`web_connect` 对每个入站帧 `asyncio.create_task(self._handle_raw_message(...))`，同一读批次的两帧会在第一个 runner 之前就绪。

### 根因

`jiuwenswarm/gateway/channel_manager/web/rea_setup_handlers.py`：

```python
# _create_job :365-386 — 去重分支返回已存在 job 的快照
        if active is not None:
            return dict(active)          # status 仍是 "queued"
# _start_job :999-1012
        payload = _create_job(kind=kind, steps=steps, plan=plan)
        if payload["status"] == "queued":   # 新建与去重两种情况都满足
            task = asyncio.create_task(runner(payload["job_id"]))
```

`_create_job` 把活跃 job（`queued`/`running`）当作去重依据，但 job 只有在 runner 首次执行 `_update_job(status="running")`（:670）之后才离开 `queued`。在这段时间里，去重分支返回的 payload 也是 `queued`，于是 `_start_job` 又为同一 `job_id` 起一个 runner。调用方无法区分“新建”与“复用”。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N4-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-01-bug.png)

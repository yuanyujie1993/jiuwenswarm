> 行号对应 develop `96e734d91`。

### 现象

开启技能包经验沉淀（`symphony.orchestration.experience.enabled`）后，每次 Symphony 捕获到的执行都会在 AgentServer 事件循环上同步遍历并 sha256 每个成员技能目录下的所有文件，再带 fsync 写 JSON。成员技能带较大资源（模型、数据集）时，整个进程的其它会话流、心跳都会卡顿；spike 中两个 100 MB 资源的技能造成约 0.3 s 停顿，与技能体积线性增长。

### 触发条件

1. 设置面板开启 SkillPack 经验沉淀（默认关闭）。
2. 一次 Symphony 编排执行结束，证据中包含若干带资源文件的成员技能。

### 根因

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

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N3-03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-03-bug.png)

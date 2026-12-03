> 行号对应 develop `96e734d91`。

### 现象

`org.expert_teams.add` 在 AgentServer 事件循环线程上直接做会话元数据的磁盘读写。写入使用 `sync_write=True`，会等待元数据写队列落盘。磁盘慢或队列积压时，同一进程的其它会话流式输出、心跳和 RPC 都会被卡住。

### 触发条件

个人版或企业版的 Web 组织模式，在团队会话里用"批量添加专家团"选择器提交一次（`org.expert_teams.add`）。

### 根因

`jiuwenswarm/server/runtime/expert_team_batch.py` 的协程里直接调用同步 I/O：
- `_add_expert_teams_in_session`：`metadata = get_session_metadata(session_id, cache_bust=True) or {}`（绕过缓存读盘），并且是在持有 `manager.get_startup_lock(session_id)` 时调用。
- `_prepare_owner`：`update_session_metadata(..., sync_write=True)`，还有 `persist_session_team_dispatch_mode` / `persist_session_team_bootstrap_mode` / `persist_session_swarmflow_config`，三者都会做读-改-写元数据。

同一文件里其它地方（`resolve_agent_group_display_identity`、`save_organization_team_identity`、`load_organization_team_identity`）都已经用 `asyncio.to_thread`，只有这几处遗漏。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N1-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N1-01-bug.png)

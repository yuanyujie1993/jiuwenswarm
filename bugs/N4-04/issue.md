> 行号对应 develop `96e734d91`。

### 现象

TUI 一次 `config.set` 同时修改 YAML 开关（如 `permissions_enabled`、`preferred_language`、`skill_evolution`）和模型字段（`model` / `api_base` / 多模态 / embed）。如果模型段的 `update_config` 事务失败，前端收到 `CONFIG_SYNC_FAILED`，但这时开关已经写入 config.yaml。AgentServer 没有收到 `AGENT_RELOAD_CONFIG`，继续按旧值运行，直到下一次成功的 config.set 或重启。`config.get` 读到的却是新值，界面显示和实际运行行为对不上。

### 触发条件

同一请求里既有 `CLI_CONFIG_YAML_SETTERS` 键，又有模型/多模态/embed 键，且 `update_config(_sync_models_embed)` 抛异常（配置写锁超时、磁盘错误、校验失败等）。

### 根因

`jiuwenswarm/common/config_panel/tui_models_handlers.py`：
- :665-687 逐个调用 YAML setter，每个都立即落盘（`yaml_updated`）。
- :821-847 模型段失败分支：

```python
        except Exception as e:
            logger.warning("[cli config.set] failed to sync models/embed: %s", e)
            if env_updates:
                ... persist_env_updates ...
            await channel.send_response(..., code="CONFIG_SYNC_FAILED")
            return            # 没有调度 reload
```

- :860-886 `_schedule_config_reload()` 定义在这个分支之后。`.env` 写失败分支专门调用了它，并注明“config.yaml 已落盘时仍需触发 reload，避免部分失败留下未生效的 YAML”。CONFIG_SYNC_FAILED 分支遇到的是同一种部分失败，却没有处理。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N4-04 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-04-bug.png)

### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 TUI

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

> 行号对应 develop `96e734d91`。

#### 现象

TUI 一次 `config.set` 同时修改 YAML 开关（如 `permissions_enabled`、`preferred_language`、`skill_evolution`）和模型字段（`model` / `api_base` / 多模态 / embed）。如果模型段的 `update_config` 事务失败，前端收到 `CONFIG_SYNC_FAILED`，但这时开关已经写入 config.yaml。AgentServer 没有收到 `AGENT_RELOAD_CONFIG`，继续按旧值运行，直到下一次成功的 config.set 或重启。`config.get` 读到的却是新值，界面显示和实际运行行为对不上。

#### 触发条件

同一请求里既有 `CLI_CONFIG_YAML_SETTERS` 键，又有模型/多模态/embed 键，且 `update_config(_sync_models_embed)` 抛异常（配置写锁超时、磁盘错误、校验失败等）。

#### 根因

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

#### 最小复现脚本

在仓库根目录保存为 `N4-04_config-set-sync-failure-skips-reload.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N4-04_config-set-sync-failure-skips-reload.py
```

<details><summary>N4-04_config-set-sync-failure-skips-reload.py</summary>

```python
"""N4-04: TUI config.set leaves already-written YAML switches un-reloaded when the
models/embed sync fails.

The YAML setters (permissions_enabled, preferred_language, ...) commit to
config.yaml first. If the subsequent models/embed transaction raises, the
CONFIG_SYNC_FAILED branch returns without scheduling AGENT_RELOAD_CONFIG,
although the .env failure branch does exactly that ("config.yaml 已落盘时仍需
触发 reload，避免部分失败留下未生效的 YAML").
"""
import asyncio
import sys

from jiuwenswarm.common.config_panel import tui_models_handlers as mod

yaml_writes = []
reloads = []


def fake_setter(value):
    yaml_writes.append(value)  # stands in for a committed config.yaml write


async def fake_clear_agent_config_cache(agent_client=None, user_id=None, send_request=None):
    reloads.append(agent_client)


def failing_update_config(mutator):
    raise OSError("simulated config.yaml write failure for models section")


mod.CLI_CONFIG_YAML_SETTERS["permissions_enabled"] = fake_setter
mod.clear_agent_config_cache = fake_clear_agent_config_cache
mod.update_config = failing_update_config
mod.persist_env_updates = lambda updates: None


class FakeChannel:
    def __init__(self):
        self.responses = []

    async def send_response(self, ws, req_id, ok=True, payload=None, error=None, code=None):
        self.responses.append((ok, code, error))


async def run(params):
    yaml_writes.clear()
    reloads.clear()
    channel = FakeChannel()
    await mod.config_set_handler(channel, object(), "r1", dict(params), None, agent_client=object())
    await asyncio.sleep(0.05)  # let fire-and-forget reload tasks run
    return channel.responses[-1], list(yaml_writes), list(reloads)


async def main() -> int:
    # Control: same YAML switch without a model change -> reload is scheduled.
    resp, writes, rl = await run({"permissions_enabled": "true"})
    print(f"control : response={resp[:2]} yaml_writes={len(writes)} reloads={len(rl)}")
    # Bug: YAML switch + model change whose models sync fails.
    resp, writes, rl = await run({"permissions_enabled": "true", "model": "glm-x"})
    print(f"failing : response={resp[:2]} yaml_writes={len(writes)} reloads={len(rl)}")
    if writes and not rl:
        print("FAIL: config.yaml switch was persisted but AgentServer reload was never scheduled")
        return 1
    print("OK: reload scheduled after partial failure")
    return 0


sys.exit(asyncio.run(main()))
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N4-04 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-04-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

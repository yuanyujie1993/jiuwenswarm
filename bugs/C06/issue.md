> 行号对应 develop `9186c085c`。

### 现象

如果设置了 `JIUWENSWARM_DATA_DIR`（多实例 / ADX 部署）或 `JIUWENSWARM_HOME`，`memory.external.provider: <插件名>` 仍然只到当前系统用户的 `~/.jiuwenswarm/plugins/memory/<name>/` 下找插件。插件放在实例数据根下会找不到：日志只有一条 warning `plugin '<name>' entry not found`，外部记忆被静默关闭。同一台机器上的多个实例还会共用、互相加载同一份插件代码，破坏实例隔离。

### 触发条件

1. 设置 `JIUWENSWARM_DATA_DIR=/path/to/instance`（`deploy/adx/gateway_handler.sh:246,320,521` 就是这样启动实例的），或设置 `JIUWENSWARM_HOME`。
2. 按“数据根下 `plugins/memory/<name>/plugin.py`”的约定安装插件，并配置 `memory.external.provider: <name>`。
3. 启动会话，`build_external_memory_rail` → `_load_plugin_provider` → `load_memory_plugin` 去 `Path.home()/.jiuwenswarm/plugins/memory` 下找，结果找不到；或者加载到另一个实例的插件。

### 根因

`jiuwenswarm/agents/harness/common/memory/plugin_discovery.py:19`（develop HEAD）：

```python
PLUGIN_ROOT = Path.home() / ".jiuwenswarm" / "plugins" / "memory"
```

这个路径在 import 时固定，直接用的是 `Path.home()`，没有走数据根取值函数 `jiuwenswarm/common/paths.py:292` `get_user_workspace_dir()`。该函数的优先级是：`JIUWENSWARM_DATA_DIR` → `get_user_home()`（`JIUWENSWARM_HOME` → `Path.home()`）/ `.jiuwenswarm`。生产调用方 `external_memory_builder.py:60-65` → `:487-506` `_load_plugin_provider` 不传 `plugin_root`，所以总是落到这个写死的路径。仓库 AGENTS.md 规定“新增路径一律走这些函数”，这里违反了该约定。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![C06 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C06-bug.png)

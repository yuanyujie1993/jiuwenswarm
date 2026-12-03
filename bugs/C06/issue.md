### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 记忆

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

> 行号对应 develop `9186c085c`。

#### 现象

如果设置了 `JIUWENSWARM_DATA_DIR`（多实例 / ADX 部署）或 `JIUWENSWARM_HOME`，`memory.external.provider: <插件名>` 仍然只到当前系统用户的 `~/.jiuwenswarm/plugins/memory/<name>/` 下找插件。插件放在实例数据根下会找不到：日志只有一条 warning `plugin '<name>' entry not found`，外部记忆被静默关闭。同一台机器上的多个实例还会共用、互相加载同一份插件代码，破坏实例隔离。

#### 触发条件

1. 设置 `JIUWENSWARM_DATA_DIR=/path/to/instance`（`deploy/adx/gateway_handler.sh:246,320,521` 就是这样启动实例的），或设置 `JIUWENSWARM_HOME`。
2. 按“数据根下 `plugins/memory/<name>/plugin.py`”的约定安装插件，并配置 `memory.external.provider: <name>`。
3. 启动会话，`build_external_memory_rail` → `_load_plugin_provider` → `load_memory_plugin` 去 `Path.home()/.jiuwenswarm/plugins/memory` 下找，结果找不到；或者加载到另一个实例的插件。

#### 根因

`jiuwenswarm/agents/harness/common/memory/plugin_discovery.py:19`（develop HEAD）：

```python
PLUGIN_ROOT = Path.home() / ".jiuwenswarm" / "plugins" / "memory"
```

这个路径在 import 时固定，直接用的是 `Path.home()`，没有走数据根取值函数 `jiuwenswarm/common/paths.py:292` `get_user_workspace_dir()`。该函数的优先级是：`JIUWENSWARM_DATA_DIR` → `get_user_home()`（`JIUWENSWARM_HOME` → `Path.home()`）/ `.jiuwenswarm`。生产调用方 `external_memory_builder.py:60-65` → `:487-506` `_load_plugin_provider` 不传 `plugin_root`，所以总是落到这个写死的路径。仓库 AGENTS.md 规定“新增路径一律走这些函数”，这里违反了该约定。

#### 最小复现脚本

在仓库根目录保存为 `C06_memory_plugin_root_ignores_data_dir.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python C06_memory_plugin_root_ignores_data_dir.py
```

<details><summary>C06_memory_plugin_root_ignores_data_dir.py</summary>

```python
"""C06 spike: memory plugin discovery ignores JIUWENSWARM_DATA_DIR / JIUWENSWARM_HOME.

Creates isolated tmp dirs for HOME, JIUWENSWARM_HOME and JIUWENSWARM_DATA_DIR,
installs a trivial plugin under the *data root* (<data>/plugins/memory/demo/),
then calls the real production entry
external_memory_builder._load_plugin_provider("demo") (no plugin_root override).

Run from repo root (env must be set before import, PLUGIN_ROOT is import-time):
  PYTHONPATH=. .venv/bin/python <this file> <scratch_dir>
"""
import os
import sys
import tempfile
from pathlib import Path

base = Path(sys.argv[1] if len(sys.argv) > 1 else tempfile.mkdtemp(prefix="c06_"))
home, jw_home, data = base / "home", base / "jw_home", base / "data"
for d in (home, jw_home, data):
    d.mkdir(parents=True, exist_ok=True)
os.environ["HOME"] = str(home)


def install(root: Path) -> None:
    p = root / "plugins" / "memory" / "demo"
    p.mkdir(parents=True, exist_ok=True)
    (p / "plugin.py").write_text("def build_provider(config):\n    return 'demo-provider'\n")


def run(label: str, expected_root: Path) -> bool:
    import importlib
    import jiuwenswarm.common.paths as paths
    import jiuwenswarm.agents.harness.common.memory.plugin_discovery as pd
    import jiuwenswarm.agents.harness.common.memory.external_memory_builder as emb

    paths._workspace_base_dir = None
    paths._user_home = None
    importlib.reload(pd)
    data_root = paths.get_user_workspace_dir()
    install(expected_root)
    got = emb._load_plugin_provider("demo")
    ok = got == "demo-provider"
    print(f"{'OK  ' if ok else 'FAIL'} {label}: get_user_workspace_dir()={data_root} "
          f"PLUGIN_ROOT={pd.PLUGIN_ROOT} plugin installed under {expected_root} -> {got!r}")
    return ok


results = []
# 1. JIUWENSWARM_DATA_DIR set: plugin installed under the data root.
os.environ["JIUWENSWARM_DATA_DIR"] = str(data)
results.append(run("JIUWENSWARM_DATA_DIR", data))
# 2. JIUWENSWARM_HOME set: data root is <JIUWENSWARM_HOME>/.jiuwenswarm.
del os.environ["JIUWENSWARM_DATA_DIR"]
os.environ["JIUWENSWARM_HOME"] = str(jw_home)
results.append(run("JIUWENSWARM_HOME", jw_home / ".jiuwenswarm"))
# 3. Control: neither set, data root == ~/.jiuwenswarm.
del os.environ["JIUWENSWARM_HOME"]
results.append(run("default (control)", home / ".jiuwenswarm"))

sys.exit(0 if all(results) else 1)
```

</details>

#### 实际输出

在 develop `ff079ac0e` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![C06 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C06-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `ff079ac0e`

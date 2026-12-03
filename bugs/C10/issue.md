### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 单Agent模式

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

> 行号对应 develop `9186c085c`。

#### 现象

`_resolve_stable_model` 的契约是“按解析后的内容缓存，编辑无需重启即生效”（`interface_deep.py:8689`）。本提交之后，`ModelFactory.resolve_selection` 在调用方不传 catalog 时，用的是最近一次 `configure()` 存下来的 `self.configuration` 快照，而不是当前的 `config.yaml`。只要某个 adapter 上还没有重跑 `configure()`：
- 修改了已有模型（api_base、api_key、model_name 等）之后，请求仍按旧参数构建客户端。
- 新增一个模型并在会话里选中之后，`_requested_model_name` 用实时的 `ModelCatalog()` 得到 `model:<新 id>`，`resolve_selection` 却拿旧快照去校验，抛出 `ModelSelectionError: unknown model_id`，这一轮对话失败。

个人版和企业版都受影响。企业版是本提交的目标场景，快照里存的是 Manager 模板，问题相同。

#### 触发条件

1. adapter 启动或上一次 reload 时执行过 `_create_model()` → `ModelFactory.configure(config)`，`model_factory.py:281` 把当时的 config 存进 `self.configuration`。
2. 之后 `get_config()` 的内容变了，但这个 adapter 还没有再走 `_create_model()`。已知会出现这种情况的路径：
   - root adapter 还没有构建 DeepAgent 实例时，reload 走 `interface_deep.py:13911-13935` 分支：只刷新 `_config_base_cache` 并级联给 session adapter，不调用 `_create_model`，factory 快照不会更新。
   - session adapter 的 reload 是懒执行的（`_mark_session_adapters_stale_for_reload`，在请求边界才执行，见 `interface_deep.py:4243-4300`），并且有多个提前返回的分支：smart permission lifecycle 下非 Host 外部输入（审批续跑、内部派发）、失败后的重试抑制、权限 reload 被推迟。走到这些分支时，模型快照不会更新。
   - 配置写回和 reload RPC 之间的窗口期，以及绕过 Web UI、直接编辑 `config.yaml` 的情况。
3. 在这个 adapter 上发起请求：走 `_resolve_stable_model` → `resolve_selection(catalog=None)`。

#### 根因

`jiuwenswarm/server/runtime/agent_adapter/model_factory.py:110-121`（develop HEAD，由本提交引入）：

```python
if catalog is None and isinstance(self.configuration, dict) and self.configuration:
    from jiuwenswarm.common.model_catalog import ModelCatalog
    catalog = ModelCatalog(self.configuration)      # configure() 时的快照
resolver = ModelSelectionResolver(catalog) if catalog is not None else ModelSelectionResolver()
```

本提交之前，`catalog=None` 时走 `ModelSelectionResolver()` → `ModelCatalog()` → `get_config()`，每次请求读取的都是实时配置。现在只要 `configure()` 跑过一次（每个正常的 adapter 都会跑），就固定使用快照。同时，上游 `_requested_model_name`（`interface_deep.py:8598`，其中 :8640、:8660 两处 `ModelCatalog()`）仍然用实时配置来决定 `requested`。两边的数据来源不一致，于是出现“上游认为存在，下游报 unknown”。

现有测试 `tests/unit_tests/test_model_resource_fixes.py::test_hot_edit_recompiles_same_selection` 用的是裸 adapter（没有调用过 `configure()`，`configuration` 为空），所以不会走到这个分支，没有发现回归。

#### 最小复现脚本

在仓库根目录保存为 `C10_model_factory_stale_configuration.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python C10_model_factory_stale_configuration.py
```

<details><summary>C10_model_factory_stale_configuration.py</summary>

```python
"""C10 spike: ModelFactory.resolve_selection now resolves against the
configuration snapshot taken by configure(), not the live config.

Uses the real JiuWenSwarmDeepAdapter (bare object, as in
tests/unit_tests/test_model_resource_fixes.py::test_hot_edit_recompiles_same_selection)
and the real _create_model() -> ModelFactory.configure(). Stubs only:
- config source (get_config) -> in-memory dict "state" (= config.yaml content)
- build_model_from_selection -> records the resolved api_base (no LLM client)

Scenario (personal edition): the adapter was configured once; the user then edits
the model (api_base) / adds a model in the Web UI. config.yaml (get_config) changes.
Until something re-runs configure() on this adapter, requests resolve against the
old snapshot.

Run from repo root:
  JIUWENSWARM_DATA_DIR=<tmp> HOME=<tmp> PYTHONPATH=. .venv/bin/python <this file>
"""
import sys
from copy import deepcopy
from types import SimpleNamespace

import jiuwenswarm.common.config as config_module
import jiuwenswarm.common.model_catalog as mc

state = {"models": {"defaults": [{
    "model_id": "mdl_a", "alias": "A", "is_default": True,
    "model_client_config": {"model_name": "m-a", "client_provider": "OpenAI",
                            "api_base": "https://old.example/v1", "api_key": "k"},
}], "groups": []}}
config_module.get_config = lambda: deepcopy(state)
mc.get_config = lambda: deepcopy(state)

import jiuwenswarm.server.runtime.model_compiler_adapter as mca
import jiuwenswarm.server.runtime.agent_adapter.interface_deep as deep


def fake_model(api_base, mcc=None):
    return SimpleNamespace(api_base=api_base, model_config={}, model_client_config=mcc or {"model_name": "m", "api_base": api_base, "api_key": "k"})


mca.build_model_from_selection = lambda resolved: fake_model(resolved.api_base)
deep.build_model_from_entry = lambda mcc, mco: fake_model(mcc.get("api_base"), mcc)

adapter = object.__new__(deep.JiuWenSwarmDeepAdapter)
adapter._create_model(deepcopy(state))          # startup / last reload
factory = adapter._get_model_factory()
print("configure() snapshot api_base:",
      factory.configuration["models"]["defaults"][0]["model_client_config"]["api_base"])

failed = False

# 1) user edits api_base of existing model (config.yaml now has the new value)
state["models"]["defaults"][0]["model_client_config"]["api_base"] = "https://new.example/v1"
m = adapter._resolve_stable_model("model:mdl_a")
ok = m.api_base == "https://new.example/v1"
failed |= not ok
print(f"{'OK  ' if ok else 'FAIL'} edit api_base: live config=https://new.example/v1, resolved model api_base={m.api_base}")

# 2) user adds a new model and selects it (live catalog accepts it)
state["models"]["defaults"].append({
    "model_id": "mdl_new", "alias": "N",
    "model_client_config": {"model_name": "m-new", "client_provider": "OpenAI",
                            "api_base": "https://n.example/v1", "api_key": "k"},
})
print("live ModelCatalog().has mdl_new:", "mdl_new" in mc.ModelCatalog().snapshot["by_id"])
try:
    m = adapter._resolve_stable_model("model:mdl_new")
    print("OK   select new model: resolved api_base=", m.api_base)
except Exception as exc:
    failed = True
    print(f"FAIL select new model: {type(exc).__name__}: {exc}")

# Control: re-running configure() (what a successful reload does) fixes it.
adapter._create_model(deepcopy(state))
m = adapter._resolve_stable_model("model:mdl_new")
print("control after configure(): resolved", m.api_base)

sys.exit(1 if failed else 0)
```

</details>

#### 实际输出

在 develop `ff079ac0e` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![C10 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C10-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `ff079ac0e`

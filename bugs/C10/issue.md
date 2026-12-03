> 行号对应 develop `9186c085c`。

### 现象

`_resolve_stable_model` 的契约是“按解析后的内容缓存，编辑无需重启即生效”（`interface_deep.py:8689`）。本提交之后，`ModelFactory.resolve_selection` 在调用方不传 catalog 时，用的是最近一次 `configure()` 存下来的 `self.configuration` 快照，而不是当前的 `config.yaml`。只要某个 adapter 上还没有重跑 `configure()`：
- 修改了已有模型（api_base、api_key、model_name 等）之后，请求仍按旧参数构建客户端。
- 新增一个模型并在会话里选中之后，`_requested_model_name` 用实时的 `ModelCatalog()` 得到 `model:<新 id>`，`resolve_selection` 却拿旧快照去校验，抛出 `ModelSelectionError: unknown model_id`，这一轮对话失败。

个人版和企业版都受影响。企业版是本提交的目标场景，快照里存的是 Manager 模板，问题相同。

### 触发条件

1. adapter 启动或上一次 reload 时执行过 `_create_model()` → `ModelFactory.configure(config)`，`model_factory.py:281` 把当时的 config 存进 `self.configuration`。
2. 之后 `get_config()` 的内容变了，但这个 adapter 还没有再走 `_create_model()`。已知会出现这种情况的路径：
   - root adapter 还没有构建 DeepAgent 实例时，reload 走 `interface_deep.py:13911-13935` 分支：只刷新 `_config_base_cache` 并级联给 session adapter，不调用 `_create_model`，factory 快照不会更新。
   - session adapter 的 reload 是懒执行的（`_mark_session_adapters_stale_for_reload`，在请求边界才执行，见 `interface_deep.py:4243-4300`），并且有多个提前返回的分支：smart permission lifecycle 下非 Host 外部输入（审批续跑、内部派发）、失败后的重试抑制、权限 reload 被推迟。走到这些分支时，模型快照不会更新。
   - 配置写回和 reload RPC 之间的窗口期，以及绕过 Web UI、直接编辑 `config.yaml` 的情况。
3. 在这个 adapter 上发起请求：走 `_resolve_stable_model` → `resolve_selection(catalog=None)`。

### 根因

`jiuwenswarm/server/runtime/agent_adapter/model_factory.py:110-121`（develop HEAD，由本提交引入）：

```python
if catalog is None and isinstance(self.configuration, dict) and self.configuration:
    from jiuwenswarm.common.model_catalog import ModelCatalog
    catalog = ModelCatalog(self.configuration)      # configure() 时的快照
resolver = ModelSelectionResolver(catalog) if catalog is not None else ModelSelectionResolver()
```

本提交之前，`catalog=None` 时走 `ModelSelectionResolver()` → `ModelCatalog()` → `get_config()`，每次请求读取的都是实时配置。现在只要 `configure()` 跑过一次（每个正常的 adapter 都会跑），就固定使用快照。同时，上游 `_requested_model_name`（`interface_deep.py:8598`，其中 :8640、:8660 两处 `ModelCatalog()`）仍然用实时配置来决定 `requested`。两边的数据来源不一致，于是出现“上游认为存在，下游报 unknown”。

现有测试 `tests/unit_tests/test_model_resource_fixes.py::test_hot_edit_recompiles_same_selection` 用的是裸 adapter（没有调用过 `configure()`，`configuration` 为空），所以不会走到这个分支，没有发现回归。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![C10 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C10-bug.png)

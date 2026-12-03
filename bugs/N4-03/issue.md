> 行号对应 develop `96e734d91`。

### 现象

在 TUI 配置面板设置 “GitCode Access Token”（`auto_harness_gitcode_access_token`）后，token 以明文写入 `<数据根>/auto-harness/config.yaml`，文件权限为 0644（umask 022 时），同机其它用户可读。同一模块写 `.env` 时已收紧为 0600（b9a864237、80bae6b1b 的修复理由正是“避免明文密钥 0644 暴露”）。

### 触发条件

POSIX（Linux/macOS），常见 umask 022；TUI `config.set` 携带 `auto_harness_gitcode_access_token`，或设置用户名/邮箱时文件已含 token（每次 `_save_auto_harness_config` 都会重写整个文件）。

### 根因

`jiuwenswarm/common/config_panel/tui_models_handlers.py:200-206`：

```python
def _save_auto_harness_config(config: dict[str, Any]) -> None:
    _AUTO_HARNESS_CONFIG_DIR.mkdir(parents=True, exist_ok=True)
    _AUTO_HARNESS_CONFIG_FILE.write_text(
        yaml.dump(config, ...), encoding="utf-8"
    )
```

`Path.write_text` 按 umask 创建文件，且对已存在的文件不改权限；`gitcode.access_token` 明文落在其中（`_update_auto_harness_gitcode_access_token` :235-241）。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N4-03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-03-bug.png)

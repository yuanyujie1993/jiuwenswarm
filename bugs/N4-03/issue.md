### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 AutoHarness

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

> 行号对应 develop `96e734d91`。

#### 现象

在 TUI 配置面板设置 “GitCode Access Token”（`auto_harness_gitcode_access_token`）后，token 以明文写入 `<数据根>/auto-harness/config.yaml`，文件权限为 0644（umask 022 时），同机其它用户可读。同一模块写 `.env` 时已收紧为 0600（b9a864237、80bae6b1b 的修复理由正是“避免明文密钥 0644 暴露”）。

#### 触发条件

POSIX（Linux/macOS），常见 umask 022；TUI `config.set` 携带 `auto_harness_gitcode_access_token`，或设置用户名/邮箱时文件已含 token（每次 `_save_auto_harness_config` 都会重写整个文件）。

#### 根因

`jiuwenswarm/common/config_panel/tui_models_handlers.py:200-206`：

```python
def _save_auto_harness_config(config: dict[str, Any]) -> None:
    _AUTO_HARNESS_CONFIG_DIR.mkdir(parents=True, exist_ok=True)
    _AUTO_HARNESS_CONFIG_FILE.write_text(
        yaml.dump(config, ...), encoding="utf-8"
    )
```

`Path.write_text` 按 umask 创建文件，且对已存在的文件不改权限；`gitcode.access_token` 明文落在其中（`_update_auto_harness_gitcode_access_token` :235-241）。

#### 最小复现脚本

在仓库根目录保存为 `N4-03_auto-harness-token-world-readable.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N4-03_auto-harness-token-world-readable.py
```

<details><summary>N4-03_auto-harness-token-world-readable.py</summary>

```python
"""N4-03: TUI config.set stores the GitCode access token in a world-readable file.

_save_auto_harness_config writes <data_root>/auto-harness/config.yaml with
Path.write_text (umask default, 0644 on typical Linux/macOS), while the same
handler module writes .env secrets with 0600 (b9a864237 / 80bae6b1b).
"""
import os
import stat
import sys

os.umask(0o022)  # the common desktop/server default

from jiuwenswarm.common.config_panel import tui_models_handlers as mod

secret = "gct_spike_secret_token_value"
mod._update_auto_harness_gitcode_access_token(secret)
path = mod._AUTO_HARNESS_CONFIG_FILE
mode = stat.S_IMODE(path.stat().st_mode)
content = path.read_text(encoding="utf-8")
print(f"file={path} mode={oct(mode)} token_in_file={secret in content}")
if secret in content and mode & 0o077:
    print("FAIL: plaintext GitCode access token is readable by group/other")
    sys.exit(1)
print("OK: token file is owner-only")
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N4-03 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-03-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

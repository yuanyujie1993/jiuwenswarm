### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 Agent Core harness

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

> 行号对应 develop `96e734d91`。

#### 现象

`diff_files` 声称输出“带行号”的统一 diff（新旧双列行号）。传入 `ignore_blank_lines=true` 时，行号按“删掉空行后的列表”计数：两份文件第 5 行的 `gamma` 被报告为第 3 行。模型/用户据此跳转、`read_file offset` 或 `edit` 时会落到错误位置。

#### 触发条件

任意模式（file / text）下 `ignore_blank_lines=true`，且变更位置之前存在空行。

#### 根因

`jiuwenswarm/agents/harness/common/tools/diff_tools.py:278-297` `_prepare_lines` 在 `ignore_blank_lines` 时直接丢弃空行，只返回字符串列表，不保留原始行号；`_diff_files_sync`（:410）把该列表交给 `difflib.unified_diff`，hunk 头 `@@ -a,b +c,d @@` 中的起始行是过滤后列表的下标；`_format_numbered_diff`（:300-340）再以 hunk 头为基数递增渲染行号：

```python
for line in raw_lines:
    item = line.rstrip() if ignore_trailing_whitespace else line
    if ignore_blank_lines and not item.strip():
        continue          # 原始行号在此丢失
    processed.append(item)
```

同一 Summary 中 `Lines: N vs M` 也是过滤后的行数，而非文件行数。

#### 最小复现脚本

在仓库根目录保存为 `N2-01_diff-ignore-blank-lines-wrong-line-numbers.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N2-01_diff-ignore-blank-lines-wrong-line-numbers.py
```

<details><summary>N2-01_diff-ignore-blank-lines-wrong-line-numbers.py</summary>

```python
"""N2-01: diff_files with ignore_blank_lines=True numbers lines after blank lines were
removed, so the reported line numbers do not match the files.

Run from the tree root:
  JIUWENSWARM_DATA_DIR=$(mktemp -d) PYTHONPATH=. python <this file>
"""
import asyncio
import re
import sys

from jiuwenswarm.agents.harness.common.tools.diff_tools import diff_files

TEXT_A = "alpha\n\nbeta\n\ngamma\n"
TEXT_B = "alpha\n\nbeta\n\nGAMMA\n"
# "gamma" is on line 5 of both inputs.


async def main() -> int:
    out = await diff_files.invoke(
        {"text_a": TEXT_A, "text_b": TEXT_B, "ignore_blank_lines": True}
    )
    print(out)
    old = re.search(r"^-\s*(\d+)\s+\| gamma$", out, re.MULTILINE)
    new = re.search(r"^\+\s+(\d+) \| GAMMA$", out, re.MULTILINE)
    old_no = int(old.group(1)) if old else None
    new_no = int(new.group(1)) if new else None
    failed = False
    if old_no != 5:
        print(f"FAIL: deleted 'gamma' reported at old line {old_no}, real line is 5")
        failed = True
    else:
        print("OK: old line number")
    if new_no != 5:
        print(f"FAIL: inserted 'GAMMA' reported at new line {new_no}, real line is 5")
        failed = True
    else:
        print("OK: new line number")
    return 1 if failed else 0


if __name__ == "__main__":
    sys.exit(asyncio.run(main()))
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N2-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-01-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

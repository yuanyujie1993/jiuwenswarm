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

用默认参数（`max_rows=50`、`max_chars=30000`）读一个列较多、单元格文本较长的表格：输出头部写 “Showing rows 1-50 of 120”，但表格在第 28 行处被字符截断；末尾的 “Call read_spreadsheet with start_row=51” 提示也被截掉。模型要么认为 1-50 行都已读到，要么按头部推断从 51 行继续，第 29-50 行被静默跳过，汇总/统计结果错误。

#### 触发条件

CSV 或 Excel，单页渲染后超过 `max_chars`（10 列 × 100 字符左右的单元格、50 行即可触发；单元格上限 120 字符，默认参数下很容易超过 30000）。

#### 根因

`jiuwenswarm/agents/harness/common/tools/spreadsheet_tools.py:208-223`（CSV）与 `:304-319`（Excel）先按 `max_rows` 取整页、写好 “Showing rows a-b of N” 和翻页提示，最后才做纯字符截断：

```python
if len(output) > req.max_chars:
    output = output[:req.max_chars] + f"\n\n[Output truncated at {req.max_chars} chars.]"
```

截断不在行边界、不修正头部中的行范围，也不重新给出下一页的 `start_row`（原提示位于末尾，被一并截掉）。对比同批引入的 `docx_tools.py`，后者在截断时会计算 `last_processed_idx` 并给出续读位置。

#### 最小复现脚本

在仓库根目录保存为 `N2-04_spreadsheet-truncation-skips-rows.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N2-04_spreadsheet-truncation-skips-rows.py
```

<details><summary>N2-04_spreadsheet-truncation-skips-rows.py</summary>

```python
"""N2-04: read_spreadsheet truncates at max_chars but still reports the full page and
drops the next-page hint, so rows are silently skipped.

Run from the tree root:
  JIUWENSWARM_DATA_DIR=$(mktemp -d) PYTHONPATH=. python <this file>
"""
import asyncio
import csv
import re
import sys
import tempfile
from pathlib import Path

from jiuwenswarm.agents.harness.common.tools.spreadsheet_tools import read_spreadsheet


async def main() -> int:
    tmp = Path(tempfile.mkdtemp())
    path = tmp / "wide.csv"
    with path.open("w", newline="", encoding="utf-8") as handle:
        writer = csv.writer(handle)
        writer.writerow([f"col{i}" for i in range(10)])
        for row in range(1, 121):
            writer.writerow([f"R{row:03d}C{c}-" + "x" * 100 for c in range(10)])

    # Default parameters: max_rows=50, max_chars=30000.
    out = await read_spreadsheet.invoke({"file_path": str(path)})
    header = out.splitlines()[0]
    shown = sorted({int(m) for m in re.findall(r"R(\d{3})C0-", out)})
    print("header:", header)
    print(f"rows actually visible: {shown[0]}..{shown[-1]} ({len(shown)} rows)")
    has_hint = "start_row=" in out
    print("next-page hint present:", has_hint)

    failed = False
    claimed = re.search(r"rows (\d+)-(\d+)", header)
    if claimed and int(claimed.group(2)) > shown[-1]:
        print(f"FAIL: header claims rows {claimed.group(1)}-{claimed.group(2)} but only up to row {shown[-1]} is visible")
        failed = True
    else:
        print("OK: header matches visible rows")
    if not has_hint:
        print("FAIL: next-page hint was cut off; rows "
              f"{shown[-1] + 1}..{claimed.group(2) if claimed else '?'} are unreachable by following the output")
        failed = True
    else:
        print("OK: next-page hint present")
    return 1 if failed else 0


if __name__ == "__main__":
    sys.exit(asyncio.run(main()))
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N2-04 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-04-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

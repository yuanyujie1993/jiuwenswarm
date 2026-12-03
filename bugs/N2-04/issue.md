> 行号对应 develop `96e734d91`。

### 现象

用默认参数（`max_rows=50`、`max_chars=30000`）读一个列较多、单元格文本较长的表格：输出头部写 “Showing rows 1-50 of 120”，但表格在第 28 行处被字符截断；末尾的 “Call read_spreadsheet with start_row=51” 提示也被截掉。模型要么认为 1-50 行都已读到，要么按头部推断从 51 行继续，第 29-50 行被静默跳过，汇总/统计结果错误。

### 触发条件

CSV 或 Excel，单页渲染后超过 `max_chars`（10 列 × 100 字符左右的单元格、50 行即可触发；单元格上限 120 字符，默认参数下很容易超过 30000）。

### 根因

`jiuwenswarm/agents/harness/common/tools/spreadsheet_tools.py:208-223`（CSV）与 `:304-319`（Excel）先按 `max_rows` 取整页、写好 “Showing rows a-b of N” 和翻页提示，最后才做纯字符截断：

```python
if len(output) > req.max_chars:
    output = output[:req.max_chars] + f"\n\n[Output truncated at {req.max_chars} chars.]"
```

截断不在行边界、不修正头部中的行范围，也不重新给出下一页的 `start_row`（原提示位于末尾，被一并截掉）。对比同批引入的 `docx_tools.py`，后者在截断时会计算 `last_processed_idx` 并给出续读位置。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N2-04 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-04-bug.png)

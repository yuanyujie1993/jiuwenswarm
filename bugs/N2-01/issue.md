> 行号对应 develop `96e734d91`。

### 现象

`diff_files` 声称输出“带行号”的统一 diff（新旧双列行号）。传入 `ignore_blank_lines=true` 时，行号按“删掉空行后的列表”计数：两份文件第 5 行的 `gamma` 被报告为第 3 行。模型/用户据此跳转、`read_file offset` 或 `edit` 时会落到错误位置。

### 触发条件

任意模式（file / text）下 `ignore_blank_lines=true`，且变更位置之前存在空行。

### 根因

`jiuwenswarm/agents/harness/common/tools/diff_tools.py:278-297` `_prepare_lines` 在 `ignore_blank_lines` 时直接丢弃空行，只返回字符串列表，不保留原始行号；`_diff_files_sync`（:410）把该列表交给 `difflib.unified_diff`，hunk 头 `@@ -a,b +c,d @@` 中的起始行是过滤后列表的下标；`_format_numbered_diff`（:300-340）再以 hunk 头为基数递增渲染行号：

```python
for line in raw_lines:
    item = line.rstrip() if ignore_trailing_whitespace else line
    if ignore_blank_lines and not item.strip():
        continue          # 原始行号在此丢失
    processed.append(item)
```

同一 Summary 中 `Lines: N vs M` 也是过滤后的行数，而非文件行数。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N2-01 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-01-bug.png)

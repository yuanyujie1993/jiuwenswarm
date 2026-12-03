**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: when a rendered page exceeded max_chars, read_spreadsheet cut the text mid-table, kept the header 'Showing rows 1-50' and dropped the trailing next-page hint, so rows after the cut were silently skipped.

Root cause: _read_csv and _format_excel_output built the full page and then applied a plain output[:max_chars] slice, without adjusting the row range or the continuation start_row.

Fix: a shared _fit_page_output helper returns the page unchanged when it fits; otherwise it keeps the largest whole-row prefix that fits, renders the header for exactly those rows and appends a note with the next start_row (also on the last page). If even the first row (or the header) does not fit, that row is shown cut and the header marks it truncated; below the max_chars ceiling the note asks to re-read the same start_row with a larger max_chars, and at the ceiling it states the row cannot be shown in full and points to the next row when one exists.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/agents/test_spreadsheet_tools.py`
- 结果：25 个通过；2100 个随机表格：不截断时与 develop 逐字一致，按提示翻页每行恰好读到一次（含超过 100000 字符的行）；性能与 develop 持平；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：仅表头和起始行越界的提前返回路径不按 `max_chars` 截断（develop 既有）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N2-04 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-04-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

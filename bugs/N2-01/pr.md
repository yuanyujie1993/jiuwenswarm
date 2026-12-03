**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: with ignore_blank_lines=true, diff_files numbered lines, hunk ranges and the Lines summary by the blank-stripped sequences, so a change on file line 5 was reported as line 3 and counts did not describe the files.

Root cause: _prepare_lines dropped blank lines without keeping their original positions or the original line count, and _format_numbered_diff derived line numbers from the filtered unified_diff hunk headers.

Fix: _prepare_lines also returns each kept line's original 1-based line number and the original line count. _format_numbered_diff maps per-line numbers and whole hunk ranges (start and span, keeping the N,0 empty-range convention) to original coordinates, and the Lines summary reports original file line counts. Without ignore_blank_lines the mapping is the identity, so output is byte-identical.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/agents/test_diff_tools.py`
- 结果：19 个通过；10 万组随机输入：不忽略空行时与 develop 逐字一致，忽略空行时行号、hunk 头与 `Lines` 均按原文；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：忽略空行时，hunk 区间可能包含正文中未列出的空行（该选项的预期表现）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N2-01 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-01-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

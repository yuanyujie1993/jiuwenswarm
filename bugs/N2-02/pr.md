**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: a user_todos description containing a '---' line, or a title containing a line break, was cut on read, and the next write of the channel persisted the loss.

Root cause: _serialize_todo_item wrote title and description verbatim, while _parse_todos_file splits items on any '---' line and reads frontmatter line by line, so such content was taken for an item boundary or dropped. The file is read with universal newlines, so a lone CR also ended a line.

Fix: descriptions are normalised to LF before writing. Only items the plain format cannot hold get an 'escaped: true' frontmatter marker; their values escape backslash and line breaks and their separator-like description lines get one more leading backslash. Unmarked items, including files written before this change, are read as before, and ordinary items are still written byte for byte as before.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/test_user_todo_writes.py`
- 结果：12 个通过；13 万轮随机读写：旧格式文件读回与 develop 一致，新写入无损往返；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：降级到修复前版本时，带转义标记的条目会显示转义文本（不会截断）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N2-02 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N2-02-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

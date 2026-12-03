**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

The rail matches external client-write tools by prefix, and its list
contains the generic name "write", so the agent's own write_memory tool
was classified as an external write and rejected in every non-LOCAL cron
session. Memory could not be written from scheduled tasks in sandbox mode.

write_memory is the SDK WriteMemoryTool: it is limited to a single file
name inside the memory directory and writes through the session's
SysOperation, like edit_memory, which the rail already allows. Exempt
that exact name; every other tool name, including write, write_text_file
and other write_* tools, is classified exactly as before.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/agentserver/test_cron_storage_rail.py`
- 结果：27 个通过（develop 上新增的 4 个 `write_memory` 用例失败）；相关 90 个通过；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：memory 目录中若预先存在指向 cron 文件的符号链接，写入会跟随链接；develop 上的 `edit_memory` 本来就有同样问题，需要在 SDK 写入前校验真实路径，属于另一个问题。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![C03 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C03-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

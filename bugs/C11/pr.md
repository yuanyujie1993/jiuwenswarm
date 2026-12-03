**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

A Chinese user whose first message carried an English traceback, code or
error text was detected as English (CJK share below 25%) and the whole
single-agent session kept English framework text, in the personal edition
as well.

- Single-agent turns now follow each turn's own detected language and fall
  back to the session language, then the preference, only when a turn is
  inconclusive.
- Detection is promote-only: the original ratio rule runs first and its
  zh / None results are returned unchanged. Only an "en" result is
  re-checked on the first 8000 characters with line-structured blocks
  (closed code fences, Python traceback / File lines, JS/Java frame lines,
  error tails at line start or glued to CJK) removed; it becomes "zh" when
  the remaining prose is at least 50% CJK. No turn can be demoted relative
  to the previous detector.
- All patterns are anchored at line starts or CJK boundaries and use
  possessive quantifiers, so stripping stays linear (worst ~2 ms on an
  8000-character head).

The system prompt, tools and rails are not affected by the per-turn
language; it only reaches the user-turn lead-in.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/common/test_i18n_translate.py`, `tests/unit_tests/agentserver/test_request_language_context.py`
- 结果：定向 218 个通过；语言相关 9 个文件 844 通过、2 跳过；经过 `_build_inputs` 的 17 个文件 615 通过；改动行 33/33、分支 18/18 覆盖；6000 条随机输入的属性测试证明“只升不降”（任何输入都不会比 develop 判得更差）；回溯最坏情况 8K 输入约 2ms（develop 0.8ms）。
- 已知遗留：英文很短、带中文名并另起一行贴代码/堆栈的消息（如 `Fix 登录页` + traceback）可能判为 zh；团队会话仍固定首轮语言；CRLF 的 JS 栈帧不剥离。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![C11 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C11-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

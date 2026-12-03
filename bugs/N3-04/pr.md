**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: the reusable skill pack confirmation card pushed as chat.ask_user_question was hard-coded Chinese, so English UI users saw a Chinese header, body, options and the appended review/risk/execution sections.

Root cause: _candidate_question and _notify_candidate in runtime/symphony/service.py built the card from Chinese literals instead of the AgentServer i18n catalog and took no language.

Fix: _candidate_question accepts a language (defaulting to resolve_preferred_language()) and renders every user-visible string through t('symphony.skillpack_offer.*'); _notify_candidate resolves the preferred language once and renders the appended sections with it. New keys are added to both zh.yaml and en.yaml; the zh values match the previous literals exactly. Option values, evolution_meta and the candidate payload are unchanged.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/symphony/test_experience_flow.py`
- 结果：symphony 与 i18n 测试 501 通过；中文卡片与 develop 逐字节一致；zh/en 各新增 17 个词条；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：预览中的 `risk` 字段前端不渲染且随确认记录持久化，未改。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N3-04 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-04-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

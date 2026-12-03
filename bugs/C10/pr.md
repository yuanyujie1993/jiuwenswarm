**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Commit 5dea077c9 made ModelFactory.resolve_selection fall back to the
configure() snapshot whenever no catalog is passed, so that enterprise
Manager template ids resolve. Every adapter runs configure(), so the
personal edition also switched to the snapshot, while the upstream
_requested_model_name still reads the live ModelCatalog(). After a model
edit (api_base, a newly added model) the adapter resolved stale settings
or failed with unknown model_id until it was configured again.

Use the snapshot only when is_enterprise(); the enterprise condition is
otherwise unchanged. The personal edition reads the live, cached config
again, as before 5dea077c9. Callers that pass a catalog are unaffected.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/test_model_resource_fixes.py`
- 结果：71 个通过；相关 28 个文件 652 通过、1 跳过；企业版模型相关 55 通过；回归用例在 develop 上失败；改动行与分支覆盖 100%；个人版 spike 通过。
- 已知遗留：企业版仍按 `configure()` 快照解析：Manager 模板改动后，没有重新 configure 的 adapter 继续用旧模板（按约束未改企业版行为）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![C10 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C10-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

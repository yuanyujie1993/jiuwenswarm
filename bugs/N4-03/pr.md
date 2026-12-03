**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: the TUI config.set path writes the plaintext GitCode access token to <data_root>/auto-harness/config.yaml, which ends up 0644 under a typical umask and is readable by other local users.

Root cause: _save_auto_harness_config used Path.write_text, which creates the file per umask and never changes the mode of an existing file, unlike the .env path in the same module that is tightened to 0600.

Fix: create the file as 0600 and strip the group/other bits of an existing file before writing, mirroring persist_env_updates. Owner bits are kept, so a file the user made read-only stays read-only and the write still fails as before. The write itself and the YAML format are unchanged.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/common/test_tui_auto_harness_config_permissions.py`
- 结果：4 个通过（修复前全部失败）；9 种原始权限实测只收紧、不放宽，只读文件仍写入失败；相关 182 通过；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：文件属于其他用户但本用户可写时，chmod 会报 EPERM（与 `.env` 处理一致）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N4-03 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N4-03-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

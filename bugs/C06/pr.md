**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

plugin_discovery fixed the plugin directory at import time as
Path.home()/.jiuwenswarm/plugins/memory, so with JIUWENSWARM_DATA_DIR or
JIUWENSWARM_HOME set, plugins installed under the data root were never
found and external memory was silently disabled, while instances on the
same machine all loaded the home-directory plugins.

Resolve it on each call as get_user_workspace_dir()/plugins/memory.
Plugins are machine-installed code, so they stay at the data root, not
under profile/. With no environment variables the path is unchanged.
PLUGIN_ROOT remains available as a read-only compatibility attribute.
The zh/en memory docs describe the resolved location.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`tests/unit_tests/agentserver/memory/`
- 结果：设置 `JIUWENSWARM_DATA_DIR` 与只设置 `JIUWENSWARM_HOME` 两种环境下，均为 367 通过、5 跳过；新用例在 develop 上 5 个失败；改动行与分支覆盖 100%；spike 三种场景通过。
- 已知遗留：`PLUGIN_ROOT` 改为只读兼容属性，给它赋值不再能重定向插件目录（仓库内没有这种用法）。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![C06 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C06-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [x] **文档**：已同步 docs/zh 与 docs/en 中的说明

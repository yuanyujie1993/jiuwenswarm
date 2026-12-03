**What type of PR is this?**
/kind bug

---

**What does this PR do / why do we need it**:

Problem: with runtime lite and isolated network mode, allowed_ips such as 1.1.1.0/24 were silently truncated to the network address (only 1.1.1.0 allowed) and IPv6 entries were silently dropped, while sandbox creation still succeeded.

Root cause: _endpoints_from_egress split each entry on '/' and discarded the prefix length, and skipped any address containing ':'. The engine admits exact (kind, address, port) endpoints only, so the create-time compile_plan preflight saw a valid public host and did not fail.

Fix: parse entries with ipaddress.ip_network. Entries whose network address is unspecified (0.0.0.0, ::, 0.0.0.0/0, ::/0), non-public IPv6 entries and unparseable entries are still ignored as on develop. Single-address entries become host endpoints, so public IPv6 hosts, which the engine supports, are now allowed as the policy intends. Multi-address ranges are kept as CIDR text and check_deployment rejects them with a clear PolicyValidationError (Lite accepts only single-host public IPs), unless the whole range lies inside a blocked_ips rule. Because start and restart re-run create, an existing Lite sandbox whose stored policy contains such ranges must be recreated. README (en/zh) documents the constraint.

---

**Which issue(s) this PR fixes**:
Fixes #<Issue 编号>

---

**Test Plan and Test result：What scenarios were tested, and what were the verification results（Function, performance, reliability, etc.）**：

- 测试文件：`jiuwenbox/tests/unit/test_lite_runtime.py`
- 结果：88 个通过；23 种配置探针与 develop 对比，只有公网网段被拒、公网 IPv6 单主机放行两处变化；改动行与分支覆盖 100%；spike 通过。
- 已知遗留：已有 Lite 沙箱的 policy 若含公网网段，start/restart 会失败，需要重建；`1.1.1.1/33` 这类非法前缀改为丢弃。

修复后在本分支上运行同样的复现脚本与新增回归用例：

![N5-03 修复后](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N5-03-fix.png)

---

**Self-checklist**:

+ - [x] **设计**：缺陷修复，无独立设计方案；修复记录见随 PR 提交的 B 文档
+ - [x] **测试**：新增 UT 随本 PR 上库，改动行与分支覆盖 100%
+ - [x] **验证**：上方列出了修复前失败、修复后通过的证据
+ - [ ] **接口**：不涉及对外接口变更
+ - [ ] **文档**：不涉及官网文档

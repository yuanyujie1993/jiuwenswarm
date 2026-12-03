> 行号对应 develop `96e734d91`。

### 现象

英文界面用户开启技能包经验沉淀后，执行结束时弹出的“发现可复用的技能包”确认卡片全部是中文：标题、正文、“创建技能包 / 暂不创建”两个选项及其说明、追加的“检查结果 / 风险与权限 / 执行说明”段落。违反 AGENTS.md 国际化约定（AgentServer 面向用户的句子须经 `jiuwenswarm.common.i18n.t` 并同时提供 zh/en）。

### 触发条件

1. 界面语言为英文，开启 `symphony.orchestration.experience.enabled`。
2. 一次成功执行产生可推荐的技能包候选（自动发现或对话工具触发），服务端推送 `chat.ask_user_question`。

### 根因

`jiuwenswarm/runtime/symphony/service.py`（96e734d91）：
- `_candidate_question` :96-150 固定中文：`"header": "发现可复用的技能包"`、`"label": "创建技能包"` / `"暂不创建"`、正文 `"系统发现这套能力组合在类似任务中表现稳定…"`、兜底 `"组合技能包"`、`"根据任务需要组合使用"` 等；函数没有语言参数。
- `_notify_candidate` :880-886 追加 `"**检查结果**…"`、`"**风险与权限**…"`、`"**执行说明**"`。
- `_prepare_skillpack_candidates` :1102 `"risk"` 字段同样为中文。

前端按通用 ask_user 卡片原样渲染这些字段（`promptRouting.ts` 只按 `rail_kind` 路由，不做翻译）。同文件 :24 已导入 `resolve_preferred_language`，:423 已用于编排语言。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![N3-04 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-04-bug.png)

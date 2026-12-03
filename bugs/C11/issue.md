> 行号对应 develop `9186c085c`。

### 现象

中文用户（个人版 `preferred_language: zh`，或企业版偏好为 zh）在新会话的第一条消息里贴了一段英文报错、文件路径或命令，例如“帮我看下这个报错：TypeError: Cannot read properties of undefined ... at ChatPanel.tsx”。这条消息被判为 `en`，并写入 `session_metadata.session_language`。此后即使用户发的全是中文，这个会话的引导句（lead-in）、框架文案、团队 rails/工具描述/persona 都保持英文。模型正文仍按 `match` 跟随用户的语言，结果就是“中文提问 → 英文框架文案 + 中文回答”混排，正是 #7491 想修掉的那类现象，只是中英方向反过来了。要恢复只能新开会话。

### 触发条件

1. 任意版本形态。个人版同样触发：B 文档第 7 条写的是“个人版仍以 yaml 为准，‘跟随 query’不在其生效范围”，但实际上 `resolve_turn_language` 在个人版也会做 query 检测，见下面的根因。
2. 新会话的第一条 chat 消息中，基本区 CJK 字符占“CJK + ASCII 字母”总数不到 25%。典型例子：一句中文加上英文报错、路径、命令或代码；或者只发了 `hi`、`ok`。
3. 之后的回合不管用什么语言，`_resolve_session_language` 都返回第一次存下的值。

### 根因

1. `jiuwenswarm/common/i18n/translate.py:153-181` `detect_query_language`：直接统计原文里 CJK 字符与 ASCII 字母的比例，不剥离代码块、URL、路径、报错堆栈，低于 25% 就判为 `en`：
   ```python
   if cjk / total >= 0.25:
       return "zh"
   return "en"
   ```
2. `jiuwenswarm/enterprise/config/preferred_language.py:172-201` `resolve_turn_language`：只要检测结果不是 None，就优先采用检测值，偏好链只在检测不出时兜底。`bind_preferred_language`（:204-212）在个人版只是 `yield _yaml_or_en()`，没有其它分叉，所以个人版的 yaml `zh` 也会被检测值覆盖。
3. `jiuwenswarm/server/runtime/agent_adapter/interface.py:426-455` `_resolve_session_language`：metadata 里有存值就直接返回存值，本轮的检测结果被忽略。`session_history.py:1860` 每次记录接纳时都把 `session_turn_language()`（也就是会话语言）写回 metadata，首轮的值因此一直保留。
4. 单 agent 的 `_build_inputs`（`interface.py:2229-2260`）把 `conversation_language` 作为 `RequestContext.turn_language`，由它决定 `UserTurn.language`，进而决定 lead-in（`user_turn.py:525`）和框架文案。团队路径按它建队，在建队时固化文案。

单独看，每一项都是 B 文档（`.agents/agent-docs/bugfix/jiuwenswarm/enterprise/config/B_20261201_2100_turn-language-follows-query.md`）记录过的取舍：25% 阈值、不剥离代码块、会话级固化。但把“对单条样本做粗糙检测”和“永久固化”叠在一起，一次误判的影响就扩大到整个会话；同时偏好链只在检测不出时兜底，已配置的偏好在第一轮也会被覆盖。

### 复现证据

在 develop 上运行复现脚本与修复 PR 新增的回归用例（红色为失败）：

![C11 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/C11-bug.png)

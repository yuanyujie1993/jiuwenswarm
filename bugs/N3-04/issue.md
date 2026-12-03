### issue处理人

issue作者自己处理

### 分支 / 模块

develop / 【通用】 自演进

### Checklist

- [x] 我已经搜索过相关问题，但没有得到预期的帮助。
- [x] 最新版本中该错误尚未修复。
- [x] 请注意，如果您提交的Bug描述缺少相应的环境信息和最小可复现的demo，我们将很难复现和解决该问题，从而降低收到反馈的可能性，甚至该问题将被关闭。

### 🐞 问题详细描述

> 行号对应 develop `96e734d91`。

#### 现象

英文界面用户开启技能包经验沉淀后，执行结束时弹出的“发现可复用的技能包”确认卡片全部是中文：标题、正文、“创建技能包 / 暂不创建”两个选项及其说明、追加的“检查结果 / 风险与权限 / 执行说明”段落。违反 AGENTS.md 国际化约定（AgentServer 面向用户的句子须经 `jiuwenswarm.common.i18n.t` 并同时提供 zh/en）。

#### 触发条件

1. 界面语言为英文，开启 `symphony.orchestration.experience.enabled`。
2. 一次成功执行产生可推荐的技能包候选（自动发现或对话工具触发），服务端推送 `chat.ask_user_question`。

#### 根因

`jiuwenswarm/runtime/symphony/service.py`（96e734d91）：
- `_candidate_question` :96-150 固定中文：`"header": "发现可复用的技能包"`、`"label": "创建技能包"` / `"暂不创建"`、正文 `"系统发现这套能力组合在类似任务中表现稳定…"`、兜底 `"组合技能包"`、`"根据任务需要组合使用"` 等；函数没有语言参数。
- `_notify_candidate` :880-886 追加 `"**检查结果**…"`、`"**风险与权限**…"`、`"**执行说明**"`。
- `_prepare_skillpack_candidates` :1102 `"risk"` 字段同样为中文。

前端按通用 ask_user 卡片原样渲染这些字段（`promptRouting.ts` 只按 `rail_kind` 路由，不做翻译）。同文件 :24 已导入 `resolve_preferred_language`，:423 已用于编排语言。

#### 最小复现脚本

在仓库根目录保存为 `N3-04_skillpack_offer_card_not_localized.py` 后运行（只调用仓库代码，外部服务与 I/O 已打桩）。问题存在时打印 `FAIL` 并以退出码 1 结束，修复后打印 `OK` 并以退出码 0 结束：

```bash
PYTHONPATH=. JIUWENSWARM_DATA_DIR=$(mktemp -d) python N3-04_skillpack_offer_card_not_localized.py
```

<details><summary>N3-04_skillpack_offer_card_not_localized.py</summary>

```python
"""N3-04: the SkillPack offer card (chat.ask_user_question pushed by
SwarmSymphonyService._notify_candidate) is hard-coded Chinese; English UI
users get a Chinese header/options/body.

Calls the real _candidate_question with English as preferred language.
Exit 1 when the bug reproduces.
"""
import inspect
import re
import sys
from types import SimpleNamespace
from unittest import mock

import jiuwenswarm.runtime.symphony.service as svc

CJK = re.compile(r"[一-鿿]")
cand = SimpleNamespace(recipe_id="r1", version=1, name="Report Pack", applicability="Weekly reports",
                       structure=(("alpha", "beta", "can_feed"),))
kwargs = {"request_id": "symphony_experience_tool_x"}
if "language" in inspect.signature(svc._candidate_question).parameters:
    kwargs["language"] = "en"
with mock.patch.object(svc, "resolve_preferred_language", lambda *a, **k: "en", create=True):
    q = svc._candidate_question(cand, **kwargs)["questions"][0]

failed = False
fields = {"header": q["header"], "question": q["question"]}
for option in q["options"]:
    fields[f"option[{option['value']}].label"] = option["label"]
    fields[f"option[{option['value']}].description"] = option["description"]
for name, text in fields.items():
    if CJK.search(text):
        failed = True
        print(f"FAIL {name} is Chinese for an English user: {text.splitlines()[0]!r}")
    else:
        print(f"OK   {name}: {text.splitlines()[0]!r}")
src = inspect.getsource(svc.SwarmSymphonyService._notify_candidate)
if CJK.search(src):
    failed = True
    print("FAIL _notify_candidate appends hard-coded Chinese sections (检查结果/风险与权限/执行说明)")
sys.exit(1 if failed else 0)
```

</details>

#### 实际输出

在 develop `96e734d91` 上运行复现脚本，以及修复 PR 新增的回归用例（红色为失败）：

![N3-04 修复前](https://raw.githubusercontent.com/yuanyujie1993/jiuwenswarm/handoff/issue-pr-guide/images/N3-04-bug.png)

### 详细的环境信息描述

- 操作系统：Linux x86_64
- Python：3.14.4（仓库支持 3.11–3.14）
- 依赖：`uv sync`（`openjiuwen` 按 `pyproject.toml` 固定在 `5eba664c`）
- 运行形态：个人版源码运行，不涉及企业版

### 其他辅助信息

修复 PR 会附带回归用例和 B 文档（`.agents/agent-docs/bugfix/...`）。

### 版本信息

develop `96e734d91`

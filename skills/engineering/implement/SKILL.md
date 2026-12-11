---
name: implement
description: "基于一份 spec 或一组工单实现某项工作。"
disable-model-invocation: true
---

实现用户在 spec 或工单中所描述的工作。

如果用户传入了工单引用，就从 issue tracker 获取它（以及它的 spec，如果有的话），并在开始前说明它的标题。如果引用有歧义，就询问。

在预先约定的接缝处，尽可能用 "tdd" 调用 Skill 工具。

定期运行类型检查，定期运行单个测试文件，最后完整运行一次测试套件。

完成后，把你的工作提交到当前分支。

然后用 "code-review" 调用 Skill 工具来评审这份工作。把任何修复作为新的提交叠加上去。

---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot 智能体模式会探索代码库、提出更改、编辑文件并运行命令。VS Code 中的 Copilot Chat 会实时显示工具调用和文件编辑，可逐项审查差异、接受或撤销更改，并通过后续提示词引导会话。

## 场景

无障碍自定义智能体正在实现高对比度模式。设计团队随后提出新增浅色模式，因此你将引导当前会话扩展工作。

## 监控进度

返回上一练习的 Copilot Chat 会话，查看智能体执行的工具调用、命令和差异。选择 **Keep** 接受更改，或选择 **Undo** 撤销并要求智能体再次尝试。可打开 **Files changed** 查看会话中的完整工作集。只批准自己认可的命令。

## 引导智能体添加浅色模式

在同一对话中发送：

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

逐项审查新的编辑。如需纠正方向，可使用 **Stop** 停止，再发送澄清提示词。沿用当前会话可以保留之前的上下文和实现方式。

## 审查工作集

提交前，在 VS Code 的 **Source Control** 中审查所有更改文件，检查 ARIA 属性、键盘导航、语义化 HTML 和本地存储持久化方式。确认无误后暂存并提交更改。

## 总结与后续步骤

你实时监控和引导了智能体会话，审查并接受或撤销文件更改，并通过后续提示词扩展工作。接下来发布无障碍更改并审查本地自定义智能体生成的内容。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

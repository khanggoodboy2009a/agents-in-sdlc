---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[GitHub Copilot 自定义智能体][custom-agents]是为开发工作流中的特定任务或领域定制的 AI 助手。可以在存储库的 `.github/agents` 文件夹中创建 Markdown 文件，提供专用指令、最佳实践、编码模式和领域知识；也可以将文件放在 `~/.copilot/agents` 中供全局使用。每个文件都包含至少带有 `name` 和 `description` 的 YAML frontmatter，以及定义行为和专业知识的 Markdown 提示词。

### 自定义智能体与智能体技能

自定义智能体是执行工作的角色，技能则是它使用的工具。智能体有独立的上下文窗口，可协调技能甚至其他智能体。本练习中的无障碍智能体会依据无障碍指南审查和更新网站，并可使用 PR 或测试技能。

> [!NOTE]
> 自定义智能体没有唯一正确的写法。应在自己的环境和场景中测试并迭代。

## 场景

Tailspin Toys 希望所有用户都能使用众筹平台。用户反馈指出，当前深色主题的文字与背景对比度不足，因此设计团队要求增加可切换的高对比度模式。你将使用自定义智能体生成此功能。

## 检查并分配给无障碍智能体

1. 在 Codespace 中打开 `.github/agents/accessibility.md`，查看 `name` 和 `description` frontmatter，以及职责、无障碍最佳实践、代码示例和常见问题。
2. 在 GitHub 上创建标题为 `Add high contrast mode to website` 的议题，说明需要高对比度切换开关并将设置保存在浏览器本地存储中。
3. 选择 **Assign to Copilot**，从自定义智能体列表中选择 **Accessibility agent**，然后选择 **Assign**。

> [!CAUTION]
> 自定义智能体必须包含 `name` 和 `description` frontmatter。

## 总结与后续步骤

你了解了自定义智能体的定义方式，并将任务分配给无障碍智能体。接下来从[智能体控制中心监控并引导会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [在组织中使用自定义智能体的准备工作][org-custom-agents]
- [在企业中使用自定义智能体的准备工作][enterprise-custom-agents]

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents

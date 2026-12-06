---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[GitHub Copilot 自定义智能体][custom-agents]是为开发工作流中的特定任务或领域定制的 AI 助手。它们由存储库 `.github/agents` 文件夹或全局 `~/.copilot/agents` 中的 Markdown 文件定义，并通过 YAML frontmatter 中的 `name`、`description` 及正文中的指令描述行为和专业知识。

智能体是执行工作的角色，技能是它可以调用的工具。智能体拥有自己的上下文，并可协调技能或其他智能体。

> [!NOTE]
> 自定义智能体没有唯一正确的写法，应针对自己的环境和场景测试并迭代。

## 场景

Tailspin Toys 希望所有用户都能访问众筹平台。由于当前深色主题的对比度不足，设计团队要求增加可切换的高对比度模式。本练习将使用已准备好的无障碍智能体实现该功能。

## 检查并使用无障碍智能体

1. 在 Codespace 中打开 `.github/agents/accessibility.md`，查看必需的 `name` 和 `description` frontmatter、无障碍职责和常见问题。
2. 在 Copilot Chat 的智能体菜单中选择 **Accessibility agent**。
3. 发送提示词：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. 审查智能体生成的 Astro、CSS 和测试更改；下一练习会继续引导同一会话。

> [!CAUTION]
> 自定义智能体必须包含 `name` 和 `description` frontmatter。

## 总结与后续步骤

你查看并使用了专用自定义智能体。下一步[监控并引导智能体工作][next-lesson]，继续在同一会话中添加浅色模式。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration

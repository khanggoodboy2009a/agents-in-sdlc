---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并通过浏览器探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

编写代码只是开发的一部分。还需要处理数据、外部服务，并让 Copilot 使用其他自动化工具。MCP 服务器可以扩展 Copilot CLI 内置的工具和服务。

本课将介绍如何：

- 了解模型上下文协议 (MCP) 及 Copilot CLI 如何使用它。
- 在尚未配置时添加 Playwright MCP 服务器。
- 让智能体通过浏览器探索筛选功能。

## 场景

单元测试和端到端测试很重要，但验证 UI 更新还需要实际与界面交互。借助 Playwright MCP，Copilot 可以像用户一样使用网站，进一步自动验证更改是否符合预期。

## 什么是模型上下文协议 (MCP)？

[模型上下文协议 (MCP)][mcp-blog-post]让 AI 智能体能够与外部工具和服务通信，从而访问最新信息并代表你执行操作。MCP 服务器充当智能体与外部工具之间的桥梁，每个服务器提供一组可访问的工具和资源。

- **[GitHub MCP Server][github-mcp]**：提供管理 GitHub 存储库、议题和拉取请求的 API。
- **[Playwright MCP Server][playwright-mcp-server]**：使用 Playwright 提供浏览器自动化能力。

GitHub 还维护了 [MCP 注册表][mcp-registry]，帮助发现并贡献生态系统中的服务器。

> [!CAUTION]
> 对待 MCP 服务器时，应像对待项目中的其他依赖项一样。使用前先审查源代码、验证发布者并考虑安全影响。

## 添加 Playwright MCP 服务器

如果 Copilot CLI 中尚未配置 Playwright MCP，请按 `/mcp add` 并设置名称 `playwright`、服务器类型 **STDIO**，然后将以下命令填入 **Command**：

```plaintext
npx -y @playwright/mcp@latest --headless --no-sandbox
```

按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存，并按 <kbd>Esc</kbd> 退出设置界面。若已配置服务器，可跳过此步骤。

## 使用 Playwright 让 Copilot 探索功能

此前你已手动确认功能行为。现在发送以下提示词，让 Copilot 使用 Playwright MCP 验证：

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

观察 Copilot 在浏览器中执行的步骤，并阅读报告，确认行为符合预期。Copilot 会启动服务器、使用 Playwright 与网站交互、停止服务器并提供报告。

## 总结与后续步骤

你了解了 MCP 和 Copilot CLI 的用法，在需要时添加了 Playwright MCP 服务器，并让智能体通过真实浏览器检查筛选功能。接下来创建[将技能与浏览器工具结合起来的 QA 自定义智能体][next-lesson]。

## 资源

- [MCP 是什么，为什么大家都在讨论？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [向 Copilot CLI 添加 MCP 服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers

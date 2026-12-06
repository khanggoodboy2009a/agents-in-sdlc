---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是简单的应用更新，通常也涉及多个文件以及运行测试等操作。Copilot 智能体模式可以探索项目结构、协调修改、运行任务并修复发现的问题。本练习将使用它为 Tailspin Toys 添加按类别和发行商筛选的功能。

## 场景和准备工作

你已在上一练习中添加 publishers helper，现在要完成筛选功能的数据层、UI 和测试。先在 Codespace 中确认上课项目和 `main` 分支正常，创建 `filtering-vscode` 分支，并使用 `npm run dev` 启动网站。检查首页和游戏详情页，了解当前功能。

## 查看待办事项和指令

在 Copilot Chat 中选择 **Agent**，查看模型选项，并询问 GitHub 存储库中的议题待办事项：

```plaintext
Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
```

选择 **Continue** 以列出议题。然后查看 `.github/instructions/ui.instructions.md` 中的架构、组件设计、可测试性和无障碍指导，以及它链接的 Astro、Tailwind CSS 和 Drizzle 指令。

## 使用 Agent 实现筛选

在 Copilot Chat 中选择 **Add Context** → **Instructions** → **ui**，确认 **Agent** 已选中，然后发送：

```plaintext
Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
```

检查智能体的探索和更改，批准运行测试，并审查生成的代码。完成后在浏览器中测试筛选功能，再选择 **Keep** 接受更改。

## 总结与后续步骤

你使用 GitHub Copilot Agent Mode 探索项目、协调 UI 和数据层更改并审查测试。接下来使用 [Playwright MCP 测试功能][next-lesson]并创建 PR。

## 资源

- [Copilot ask、edit 和 agent 模式][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

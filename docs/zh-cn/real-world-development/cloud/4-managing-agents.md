---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前几项练习中，你让 Copilot 云智能体处理了三项改进体验和添加功能的任务。云智能体虽然异步自主工作，但监控任务仍很重要。GitHub 的[智能体页面][agents-page]是任务控制中心，可查看有未完成 PR 的智能体任务、查看它们执行的操作，并在会话进行时提供引导。

本练习将介绍如何使用智能体页面监控任务，并在会话进行中要求增加功能。

## 场景

团队在要求添加高对比度模式后，意识到也应支持浅色模式。由于智能体已经在更新网站样式并添加切换功能，可以引导它在高对比度之外增加浅色模式。

## 查看云智能体任务

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务，例如更新文档、生成游戏 API 和添加高对比度模式。
3. 选择运行中的任务，查看 Copilot 检出存储库、准备环境、设置 MCP 服务器和完成任务的过程；右侧 PR 区域可用于查看 PR 和更改文件。

> [!NOTE]
> 显示的具体步骤会因 Copilot 的工作状态和采用的方法而异。

## 引导正在进行的会话

1. 选择负责添加高对比度模式的会话，等待它完成设置并开始工作。
2. 在 **Steer active session while Copilot is working** 对话框中发送：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

3. 按 <kbd>Enter</kbd> 发送，并确认 Copilot 接受了这项新要求。

Copilot 会先完成当前步骤，再将新请求加入工作流程。

## 总结与后续步骤

你使用 Copilot 智能体页面监控任务，并将浅色模式要求加入正在进行的会话。接下来[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

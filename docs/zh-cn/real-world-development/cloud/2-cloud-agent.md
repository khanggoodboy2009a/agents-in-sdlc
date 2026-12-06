---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot 云智能体可在后台自主处理更新代码、添加功能等任务，并创建草稿 PR 供开发者审查。它适合处理容易被推迟的技术债务，让开发者可以专注于其他工作。

本练习将介绍如何自定义代码生成环境、安全执行操作、编写范围明确的议题并将任务分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务：项目缺少文档，需要为导出的函数添加 TSDoc 注释；设计团队还希望在游戏详情页显示同类别的相关游戏，以便进行用户体验验收测试。这些工作可以交给云智能体异步处理。

## 了解云智能体

通过[分配 GitHub 议题][assign-issue]启动云智能体会话后，Copilot 会创建草稿 PR、设置环境并开始工作。你可以在会话进行中或完成后查看其过程；解决方案准备好审查时，Copilot 会在 PR 中通知你。任务仍需明确范围并由人审查。

## 检查自定义指令和环境

查看 `.github/copilot-instructions.md` 中的 **Code standards**（特别是 TypeScript 和 TSDoc 规范），以及 `.github/instructions/unit-tests.instructions.md` 的 `applyTo` frontmatter。

云智能体通过 GitHub Actions 配置执行环境。项目中的 `.github/workflows/copilot-setup-steps.yml` 已安装 Node.js、项目依赖、Playwright 浏览器并设置 SQLite 数据库。该工作流使用 `workflow_dispatch`，可以从存储库的 **Actions** 选项卡手动测试。

## 分配文档任务

在 GitHub 上创建标题为 `Code lacks documentation` 的议题，说明需要为有助于理解行为的函数和方法添加 TSDoc 注释。选择 **Assign to Copilot**，再选择 **Assign**。查看生成的 PR、待办列表和 **View session** 会话记录。会话准备环境并分析项目需要数分钟。

## 分配相关游戏功能

创建标题为 `Show related games on the game details page` 的议题，并说明需求：在 `src/lib/` 添加数据访问 helper，返回同类别但不包括当前游戏的其他游戏；在详情页显示“Related games”区域；处理没有相关游戏的情况；为 helper 添加单元测试；创建 PR 前确保所有测试通过。将议题分配给 Copilot，随后可以继续其他工作。

## 总结与后续步骤

你探索了如何自定义生成环境、保障操作安全、定义范围明确的任务并分配议题。接下来了解如何[创建并使用自定义智能体][next-lesson]。云智能体也支持 MCP 服务器，并会读取前面练习中配置的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment

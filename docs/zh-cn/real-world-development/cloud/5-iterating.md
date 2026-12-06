---
title: "练习 5 - 迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

本练习将审查 Copilot 为改进体验和添加功能而创建的代码：文档、相关游戏功能，以及高对比度和浅色模式。生成式 AI 不会改变软件设计和 DevOps 的基本原则；仍需审查生成代码并遵循常规流程。

## 云智能体的安全机制

云智能体异步且无人值守地工作，因此受到以下约束：

- Copilot 对存储库只有读取权限，对工作分支才有写入权限。
- 它在 GitHub Actions 的独立临时环境中运行。
- 运行 GitHub Actions 工作流前必须由人员批准。
- 默认限制对外部资源（包括 MCP 服务器）的访问。

## 审查并迭代 PR

在 GitHub 上打开 Copilot 为文档任务创建的 PR，检查 **Files changed** 中的 TSDoc 注释、TypeScript 规范和文件说明。回到对话选项卡，按需要批准并运行工作流，确认单体 Astro 应用的检查通过。

如需改进，可以在 PR 评论中提及 `@copilot`，请求补充文件头注释、TSDoc 或应用结构 README。选择 **View Session** 监控新会话，完成后再次审查差异。也可对相关游戏和无障碍功能 PR 执行相同审查；必要时检出 Copilot 创建的分支并在 Codespace 手动测试。

## 继续委派（可选）

可以创建并分配更多待办事项，例如游戏详情页的支持者兴趣表单、游戏列表分页或数据访问 helper 的输入验证和错误处理。

## 总结与后续步骤

你检查了自定义指令的效果，将议题分配给云智能体，使用自定义无障碍智能体并通过智能体页面引导会话，最后审查和迭代了 Copilot 的 PR。还可以继续学习 [VS Code 练习路径](../../vscode/)或 [CLI 练习路径](../../cli/)。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置云智能体防火墙][agent-firewall]

[previous-lesson]: ../4-managing-agents/
[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

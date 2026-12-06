---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选功能、指令、技能更新、QA 配置文件和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选功能实现、指令更新、技能更新、质量保证 (QA) 配置文件和测试都保存在同一分支上。现在一起审查这些更改并创建拉取请求。本次将使用 **Agent Merge** 管理合并流程；之前的星级评分 PR 则由你手动合并。

> [!NOTE]
> 通常会将功能、指令更新、技能更新和 QA 智能体拆分到几个 PR 中。为简化研讨会，这些筛选和质量工作都保存在同一对话和分支中，并通过本 PR 提交。

本课将介绍如何：

- 了解 Agent Merge 以及它如何自动处理合并流程。
- 检查完整的功能更改和验证证据。
- 创建筛选功能 PR。
- 审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

整个筛选工作流都使用 Copilot 规划、实现并验证了功能。现在 Tailspin Toys 希望自动处理剩余 PR 工作，同时让开发者掌控合并授权。

## 了解 Agent Merge

**Agent Merge** 会自动处理合并 PR 所需的后续工作。启用后，Copilot 会处理阻碍 PR 合并的事项，包括修复持续集成 (CI) 检查失败、回应审查意见，以及在需要时变基；在存储库允许的情况下，之后会启用 GitHub 自动合并。

此前你一直自行选择 **Merge pull request**。启用 Agent Merge 前，必须先审查更改并确认它已准备就绪。

## 使用 Agent Merge 管理 PR

1. 返回 Codespace。
2. 输入 `/agent`，在选项中选择 **Default** 并按 <kbd>Enter</kbd>。
3. 输入 `/pr create` 创建 PR。
4. 输入 `/pr agentmerge` 启用 Agent Merge。
5. Copilot 会监控 PR 的持续集成；所有检查通过后，它会执行合并。
6. 确认 Copilot 报告类似“PR #14 was squash-merged successfully”的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需的批准、分支保护、合并队列、存储库设置或权限限制。如果合并受阻，请阅读报告的原因，并在存储库允许时按正常审查流程手动完成合并。

## 总结与后续步骤

你自动化了开发流程的多个环节，包括生成代码、测试和验证代码，以及处理 PR。接下来探索用于上下文、模型、共享和可选委派的[实用 Copilot CLI 斜杠命令][next-lesson]。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

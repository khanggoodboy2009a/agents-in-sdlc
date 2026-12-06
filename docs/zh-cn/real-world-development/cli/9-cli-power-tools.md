---
title: "第 9 课 - GitHub Copilot CLI 斜杠命令"
description: "探索管理上下文、选择模型、共享会话和可选委派给云智能体的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI 提供许多斜杠命令，可用于访问高级功能、查看幕后信息和调整配置。你已使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr`。本课将探索其他实用命令。

本课将介绍如何：

- 使用 `/context` 和 `/compact` 查看 Copilot 如何管理对话上下文。
- 使用 `/model` 查看可用模型。
- 了解 `/share` 如何导出或共享会话。
- 探索并行工作、工作树和委派给云智能体的可选命令。

## 场景

核心 CLI 工作流已完成。现在探索管理上下文、切换模型、共享会话，以及可选委派给 [Copilot 云智能体][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理大型或复杂任务时，可能会接近模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话；也可以通过斜杠命令查看或压缩上下文。

1. 返回 Codespace；如果尚未打开 Copilot CLI，请从存储库根目录启动。
2. 输入 `/context`，查看模型、当前 token 用量，以及系统指令、工具、消息和可用空间的分配。
3. 输入 `/compact` 压缩对话。
4. 再次输入 `/context` 并比较结果。如果对话本来就很短，变化可能不明显。

> [!NOTE]
> Copilot CLI 会在上下文窗口接近上限时自动压缩内容。想自行决定时机可用 `/compact`；切换到无关任务并需要全新对话时，使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有优势，开发者也有不同偏好。输入 `/model` 查看模型和用量信息，然后保留当前模型、选择其他模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

输入 `/help` 并查看当前版本中的 `/share` 选项。该命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布 GitHub gist。共享前请审查导出内容，其中可能包含提示词、回复和项目细节。发布链接或 gist 是可选的；不要公开团队不打算共享的存储库或对话内容。

## 可选：扩展并行工作或委派任务

核心研讨会已完成。Copilot CLI 还提供以下命令：

- `/fleet`：将相互独立的子任务分配给子智能体并行执行。
- `/worktree`：为单独任务创建隔离的 Git 工作树。
- `/delegate`：将任务发送给异步工作的 Copilot 云智能体；它可能会创建 PR。

这些命令可能创建额外工作树或远程工作，因此均为可选。尝试前先创建范围明确的新任务，并按常规流程审查结果。要进一步了解异步智能体，请继续学习[云智能体研讨会][cloud-workshop]。

## 总结与后续步骤

你使用斜杠命令配置 Copilot CLI、共享会话并查看其内部状态。接下来[回顾所学内容][next-lesson]并了解后续步骤。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot 云智能体][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/

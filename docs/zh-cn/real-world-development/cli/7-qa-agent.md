---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建 QA 自定义智能体，将议题需求、quality-checks 技能和 Playwright MCP 整合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。本课将把这些能力整合到一个具有明确 QA 流程的自定义智能体中。

本课将介绍如何：

- 了解自定义智能体如何结合指令、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置文件。
- 选择 QA 智能体，根据筛选议题审查其发现。

## 场景

在创建拉取请求 (PR) 前，Tailspin Toys 希望一致地检查需求、代码质量、自动化检查、测试覆盖率和浏览器行为。自定义智能体可以协调 QA 流程并生成可复用报告。

## 什么是自定义智能体？

自定义智能体是在 Markdown 配置文件中定义的 Copilot 专用角色。配置文件说明智能体的用途、指令和可用工具。本课将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

各类自定义项各有用途：存储库指令描述团队标准；`quality-checks` 技能封装可重复检查；Playwright MCP 提供浏览器工具；QA 配置文件则指导 Copilot 使用这些能力评估需求并报告结果。它们不会取代彼此，也不需要另开对话。

## 创建 QA 配置文件

1. 返回 Codespace，确认筛选对话处于 Interactive 模式。
2. 让默认智能体创建配置文件：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置文件

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 检查 frontmatter：`description` 为必需字段，`name` 为可选字段。
3. 确认指令要求 QA 从需求出发、遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 提供证据、修改实现代码前先询问，并且不会提交更改或创建 PR。
5. 如果缺少任何职责或边界，要求默认智能体修订后再继续。

## 根据议题运行 QA

Copilot CLI 会在对话启动时加载项目智能体。创建配置文件后，恢复同一筛选对话，并选择 QA 智能体：

```plaintext
/agent QA
```

> [!NOTE]
> 刚创建的智能体可能不会立即出现在可用智能体列表中。使用上述命令即可启用。

然后发送：

```plaintext
Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
```

阅读智能体完成后的报告。

## 总结与后续步骤

你添加了可复用的专家角色，并审查了它的工作。现在实现、技能更新、QA 配置文件、测试和验证报告都已准备好供审查。接下来将它们汇总到[功能 PR 并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration

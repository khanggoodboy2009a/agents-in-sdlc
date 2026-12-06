---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

上下文对生成式 AI 至关重要。指令文件让 Copilot 了解代码生成应遵循的项目规范。本练习将先使用现有规则生成 publishers helper，再添加存储库级标准并重试相同提示词，观察结果变化。

## 指令文件和场景

Tailspin Toys 的实践包括：数据层始终需要单元测试；UI 使用深色主题并具有现代感；代码应包含 TSDoc 文档；每个文件开头应有说明用途的注释。

`.github/copilot-instructions.md` 为存储库中的每个请求提供项目级上下文；`.github/instructions/*.instructions.md` 可针对特定语言、文件类型或任务提供指导。查看 `.github/instructions/unit-tests.instructions.md` 的 `applyTo` 字段，以及 `drizzle.instructions.md` 中指向相关规则和示例的链接。

## 创建分支并比较生成结果

在 Codespace 中创建 `custom-instructions` 分支，并打开 Copilot Chat 的新会话。选择 Agent，打开 `src/lib/publishers.ts`，发送：

```plaintext
Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
```

查看生成代码，注意它是否使用类型化 `db` 参数、是否包括测试，以及是否缺少 TSDoc 和文件级说明。

## 更新标准并再次运行提示词

在 `.github/copilot-instructions.md` 的 **Code formatting requirements** 下添加以下规则：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存后在 Copilot Chat 中开启新会话，重新打开 `src/lib/publishers.ts`，发送相同提示词并审查文件头注释和 TSDoc。

## 提交并合并更改

检查 `git status`，暂存指令更新和 helper 文件（以及适用的测试），提交并推送分支。让 Copilot 查找与更新指令有关的议题并创建 PR；审查后请求合并，并将本地分支切回 `main`。

## 总结与后续步骤

你查看了项目和路径范围指令，添加了存储库级标准，并观察生成代码如何应用该标准。下一步使用[智能体模式][next-lesson]实现筛选功能。

## 资源

- [GitHub Copilot 指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的五个提示][copilot-instructions-five-tips]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

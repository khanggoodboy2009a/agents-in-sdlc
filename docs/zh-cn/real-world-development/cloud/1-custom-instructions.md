---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

使用生成式 AI 时，上下文很重要。[指令文件][instruction-files]让 Copilot 不仅了解要做什么，也了解如何完成任务。云智能体异步处理 GitHub 议题，因此本练习将添加一项存储库级标准，稍后在审查其 PR 时观察指令的效果。

## 指令文件

Tailspin Toys 的开发规范包括：数据层始终需要单元测试；UI 使用深色主题并具有现代感；代码应包含 TSDoc 文档；每个文件开头应有说明用途的注释。

`.github/copilot-instructions.md` 为存储库中的每个请求提供项目级指令；`.github/instructions/*.instructions.md` 则针对特定语言、文件类型或任务提供指导。查看存储库中的这两种文件，以及 `unit-tests.instructions.md` 的 `applyTo` 字段和 `drizzle.instructions.md` 中的交叉链接。

## 添加存储库级规范

云智能体会从议题目标分支读取指令。它将在后续练习中从 `main` 分支开始工作，因此这项更新必须先合并到 `main`。

1. 在 Codespace 终端中创建并切换到分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. 打开 `.github/copilot-instructions.md`，在 **Code formatting requirements** 下添加：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. 保存文件，提交并推送分支：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   git push -u origin custom-instructions-cloud
   ```

4. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的 PR 并合并。否则，下一课分配给 Copilot 的议题不会使用这些更新。

## 总结与后续步骤

你了解了 Copilot 如何读取项目指令，并向 `.github/copilot-instructions.md` 添加存储库级标准。后续练习会展示这些标准如何影响云智能体创建的 PR。接下来将第一个议题分配给 [Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的五个提示][copilot-instructions-five-tips]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

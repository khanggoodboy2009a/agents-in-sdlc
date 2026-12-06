---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，先创建 Tailspin Toys 存储库副本、启动用于练习的 [Codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 可以使用。

## 设置练习存储库

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 选择 **Use this template**，再选择 **Create a new repository**。
3. 如果在 GitHub 或 Microsoft 主办的活动中参加研讨会，请遵循导师的说明；否则，在有权使用 GitHub Copilot 的组织中创建存储库。
4. 记下存储库路径 (**organization-or-user-name/repository-name**)。

创建存储库时会自动生成 GitHub 议题待办事项，后续练习会用到这些议题。

## 创建 Codespace

在新存储库中选择绿色 **Code** 按钮，打开 **Codespaces** 选项卡，再选择 **+** 创建 Codespace。创建可能需要几分钟。

> [!CAUTION]
> 后续练习还会使用此 Codespace。暂时不要关闭浏览器标签页。

本研讨会也可在本地 [dev container][dev-containers] 中运行。在 VS Code 中打开克隆的存储库，选择 **Reopen in Container**，即可构建与 Codespace 相同的开发容器。

## 使用 GitHub Copilot Chat 和智能体模式

Codespace 通常已安装 GitHub Copilot Chat 扩展。若未安装，可从 [Visual Studio Code Marketplace][copilot-chat-extension] 安装。返回 Codespace，在编辑器中打开 **Copilot Chat**，输入 `Hello world` 并按 Enter；如系统要求登录，请按提示完成身份验证。

## 总结和后续步骤

你创建了练习存储库并开始创建 Codespace。接下来进入[练习 1：自定义指令][next-lesson]，向 Copilot 介绍项目规范。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/

---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习前，创建自己的 Tailspin Toys 存储库副本，并启动一个用于编辑指令文件、审查云智能体工作的 [Codespace][codespaces]。

## 设置练习存储库

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在存储库页面选择 **Use this template**，再选择 **Create a new repository**。

    ![存储库页面上的 Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果在 GitHub 或 Microsoft 主办的活动中参加研讨会，请遵循导师的说明；否则，在有权使用 GitHub Copilot 的组织中创建存储库。

    ![填写了模板存储库设置的创建表单](../../../_images/ex0-repository-settings.png)

4. 记下存储库路径 (**organization-or-user-name/repository-name**)，后续练习会用到。

## 创建 Codespace

接下来使用 Codespace 完成练习。进入新创建的存储库，选择绿色 **Code** 按钮，然后打开 **Codespaces** 选项卡并选择 **+** 创建 Codespace。创建可能需要几分钟。

> [!CAUTION]
> 后续练习还会使用此 Codespace。暂时将它保留在浏览器标签页中。

本研讨会也可在 Codespace 或本地 [dev container][dev-containers] 中运行。若要在本地运行，请在 VS Code 中打开克隆的存储库，并在提示时选择 **Reopen in Container**。

## 总结和后续步骤

你创建了练习存储库并开始创建 Codespace，之后会用它配合 Copilot 云智能体工作。接下来添加云智能体会遵循的自定义指令，进入[练习 1][next-lesson]。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[next-lesson]: ../1-custom-instructions/

---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 确定方案、使用 Autopilot 根据议题构建筛选功能，并在 Interactive 模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

前一课为项目添加了一个小功能。较大的更改需要更完善的流程。GitHub Copilot CLI 可以融入组织现有的开发流程。本课将从议题出发生成新功能，验证代码和行为，最后准备将更改合并到项目中。

> [!NOTE]
> 后续功能工作将沿用同一对话和分支。实际工作中通常会为不同类型的文件创建不同分支或 PR；本研讨会使用简化方式，以便聚焦核心概念。

本课将介绍如何：

- 根据 GitHub 议题开始新的 Copilot 对话。
- 在 Plan 模式中确定需求。
- 使用 Autopilot 模式实现功能。
- 审查代码并在转发的浏览器中手动验证功能。

之后还会更新存储库指令、自定义 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体并创建功能 PR。

## 场景

Tailspin Toys 的目录不断扩大，访客需要按类别和发行商筛选游戏。待办事项中的议题描述了该功能，但组合类别等细节需要在编码前确定。使用 Plan 模式解决这些问题，再授权 Autopilot 实施明确范围的更改。

## 背景

引入 AI 编码智能体不会改变开发的基本流程。常见步骤包括：从已记录的议题开始、制定计划、构建并审查代码、运行测试、手动验证功能、创建 PR，并在代码审查和持续集成完成后合并。

> [!NOTE]
> 不同团队和组织的具体流程会有所不同，但大多与上述流程相似。

遵循标准流程可以确保 AI 生成的代码满足需求，并像手写代码一样经过审查。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换模式：

- **Interactive**：与智能体协作；智能体提出更改并等待输入。
- **Plan**：智能体先制定计划，但不能编辑项目文件。
- **Autopilot**：智能体自主编写代码、运行测试并迭代，直至任务完成。

先在 Plan 模式中审查计划，再使用 Autopilot 实施。

## 从议题开始

1. 返回 Codespace；如果已停止，请重新启动。
2. 确认星级评分 PR 已合并。
3. 更新 `main` 并创建筛选功能分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

4. 运行 `copilot --yolo` 启动 Copilot CLI。
5. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡，按 <kbd>A</kbd> 显示所有议题。
6. 使用方向键选中 **Allow users to filter games by category and publisher**，按 <kbd>C</kbd> 将议题加入提示词并返回 **Session** 选项卡。提示词中会出现 `#7` 或类似编号，`#` 可将 GitHub 议题或 PR 加入上下文。

## 规划筛选功能

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式，确认提示词下方显示 **Plan**。
2. 在议题引用后输入：

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Copilot 会探索项目并确定实现方案。回答它提出的有关筛选行为的问题。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划，检查内容，并要求修订不符合决定的部分。

## 批准 Autopilot

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中含义相近的选项。
2. 确认提示词下方显示 **Autopilot**。
3. 观察 Copilot 按计划生成代码并运行测试。

> [!NOTE]
> 批准后可能会立即开始实现，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为已完成。

## 审查并验证实现

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Interactive 模式。
2. 输入 `/diff`，检查筛选实现和测试，并与议题及规划决定进行比较。
3. 按 <kbd>Esc</kbd> 退出差异视图。
4. 检查项目检查的结果，并要求 Copilot 解决失败项。

## 探索新功能

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 测试类别筛选、发行商筛选，以及计划中约定的组合；确认重置和无结果时的行为符合议题及决定。
4. 返回 Codespace，并让 Copilot 停止它启动的开发服务器。

## 总结与后续步骤

你使用不同的对话模式构建并审查了功能：从 GitHub 议题开始，在 Plan 模式中确定需求，在 Autopilot 模式中实现，并在转发浏览器中手动验证。接下来通过[自定义指令][next-lesson]深入了解如何让代码遵循已记录的实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/

---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "查看存储库指令、添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文很重要。如果任务有特定做法，应让 Copilot 能够获得相应指导。[指令文件][instruction-files]不仅描述想要什么代码，也说明代码应如何组织。构建筛选功能后，本课将查看 Copilot 使用的指令、添加文档标准并将其应用于代码。

本课将介绍如何：

- 了解存储库指令和按路径限定的指令文件如何提供给智能体。
- 更新指令文件以确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

Tailspin Toys 有一套开发规范，包括：注释应解释意图和不明显的决定，而不是复述代码；`db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值（如适用，也包括可注入的 `db` 参数）；可复用 Astro 组件应说明 `Props` 接口；代码更改时应维护注释；现有格式和 lint 指南应继续保留。

## 指令文件

自定义指令为 Copilot 提供上下文和偏好，帮助它理解编码风格和要求。可以在整个存储库范围内提供指令，也可以针对特定文件类型提供任务级指导：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送的单个指令文件，适合存放适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供指导的文件。

> [!NOTE]
> 不同环境支持的其他指令格式可能不同。依赖特定格式前，请查看[自定义指令支持参考][custom-instructions-support]。

有效做法包括：将项目结构和全局编码规范放在 `copilot-instructions.md`；将单元测试、Astro 组件或数据层等专用规则放在 `*.instructions.md`；使用清晰自然的语言并提供示例。

> [!TIP]
> GitHub Copilot 项目应有一组完善的指令文件。项目中包含 [UI 指令][ui-instructions]和 [Astro 指令][astro-instructions]等示例。Copilot 也可以帮助生成指令文件；不同界面提供的入口不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions** 或 Copilot CLI 中的 `/init`。也可以从 [awesome-copilot][awesome-copilot] 获取模板。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义指令文件

在编辑器或 GitHub 网页中打开并查看 `.github/copilot-instructions.md` 及 `.github/instructions/` 中的指令文件。注意 `unit-tests.instructions.md` 顶部的 `applyTo` 字段如何指定适用的文件 glob，以及 `drizzle.instructions.md` 如何链接到其他指令和项目文件。

## 更新指令文件以符合团队规范

在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，并在最后添加：

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

文件会自动保存。Copilot CLI 会在对话启动时加载存储库指令；保存后退出并恢复筛选对话，以便在保留上下文的同时加载新规则：

```bash
copilot --resume
```

然后发送：

```plaintext
We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
```

输入 `/diff`，检查 TypeScript 文件中的 TSDoc 注释是否准确描述代码。

## 总结与后续步骤

你探索了 Copilot CLI 如何获取存储库和路径范围指令，更新了存储库指令，并观察这些指令对代码的影响。接下来[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建有效自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot：指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

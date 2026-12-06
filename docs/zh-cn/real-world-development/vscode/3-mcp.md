---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

使用智能体模式构建筛选功能后，应在创建 PR 前确认功能可在浏览器中正常运行。本练习将连接 **Playwright MCP 服务器**，让 Copilot 在真实浏览器中测试功能，然后发布分支并创建 PR。

## 什么是模型上下文协议 (MCP)？

[模型上下文协议 (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) 是智能体与外部工具和服务通信的标准方式。MCP 服务器充当智能体与工具的桥梁；GitHub MCP 可管理存储库、议题和 PR，Playwright MCP 则可自动化浏览器。

> [!CAUTION]
> 使用 MCP 服务器前，应像审查其他依赖项一样审查其源代码、验证发布者并考虑安全影响。只使用信任的服务器，并谨慎授予敏感资源或操作的访问权限。

## 检查并添加服务器配置

打开 `.vscode/mcp.json`。项目模板已经配置远程 GitHub MCP 服务器。再添加 Playwright 服务器：

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

保存后，可选择配置上方的 **Start** 启动 Playwright，并确认信任服务器。VS Code 也会在 Copilot 首次需要其工具时按需启动。

> [!NOTE]
> 若报告找不到浏览器，可运行 `npx playwright install chromium` 后重试。

## 使用浏览器测试筛选功能

应用应运行在 `http://localhost:4321`。发送提示词，让 Copilot 打开游戏页面、记录游戏数量、分别应用类别和发行商筛选、组合两个筛选，并报告观察结果和异常。Playwright MCP 使用页面的无障碍树，而非截图，因此功能检查也能提供基本的无障碍验证。

## 发布分支并创建 PR

在 **Source Control** 中审查 Copilot 的更改并提交，选择 **Publish** 推送分支。随后在 Copilot Chat 开启新会话、选择 **Agent**，请求它找到类别和发行商筛选议题并为当前分支创建关联 PR。打开 PR 审查，但不要合并。

## 总结与后续步骤

你使用 MCP 扩展 Copilot、添加 Playwright 服务器、在浏览器中测试功能并创建 PR。接下来创建[用于无障碍审查的自定义智能体][next-lesson]。

## 资源

- [MCP 是什么，为什么大家都在讨论？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration

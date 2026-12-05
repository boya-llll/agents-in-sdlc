---
title: "练习 3 - 使用 Playwright MCP 测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是模型上下文协议（MCP）？

[模型上下文协议（MCP）][mcp]允许 Copilot 连接外部工具。本练习使用 Playwright MCP 在浏览器中测试应用。

## 查看 MCP 配置

检查 VS Code 中已配置的 MCP 服务器，并确认 Playwright 可用且已获得必要批准。

## 添加 Playwright MCP 服务器

在 VS Code 的 MCP 配置中添加或启用 Playwright，并启动服务器。启动前审查配置中的命令和权限。

## 启动并信任服务器

确认服务器状态正常，并只授予完成验证所需的权限。

## 测试筛选功能

要求 Copilot 在浏览器中：

- 打开游戏列表。
- 测试分类筛选和出版商筛选。
- 检查组合筛选与空结果。
- 报告页面中的可观察结果。

## 发布分支并创建拉取请求

审查生成差异，运行项目测试，然后推送分支并创建拉取请求。

## 总结和后续步骤

你已将浏览器验证纳入智能体工作流。接下来创建并使用自定义智能体。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp]: https://modelcontextprotocol.io/

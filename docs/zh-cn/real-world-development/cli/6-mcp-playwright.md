---
title: "练习 6 - 使用 Playwright MCP 验证功能"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

## 场景

筛选功能已实现，现在需要在真实浏览器中验证行为。Playwright MCP 可以让 Copilot 运行浏览器、检查页面并报告可观察结果。

## 什么是模型上下文协议（MCP）？

[模型上下文协议（MCP）][mcp]允许 Copilot 调用外部工具和数据源。本练习使用 Playwright MCP 与浏览器交互。

## 添加 Playwright MCP 服务器

在 Copilot CLI 中运行 `/mcp`，添加或确认 Playwright MCP 服务器已配置，并检查服务器状态。

## 请 Copilot 通过 Playwright 探索功能

向 Copilot 发送自然语言任务，要求：

- 启动应用并打开游戏列表。
- 测试分类筛选和出版商筛选。
- 检查空结果、重置和组合筛选。
- 报告浏览器中观察到的具体结果。

审查自动化执行的差异和截图，不要把“工具已运行”视为功能验证；应确认页面行为符合预期。

## 总结和后续步骤

你已使用 MCP 将浏览器验证纳入 Copilot 工作流。接下来创建并使用 QA 智能体。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp]: https://modelcontextprotocol.io/

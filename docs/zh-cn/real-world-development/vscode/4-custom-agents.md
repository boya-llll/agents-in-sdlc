---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents]是存放在 `.github/agents` 中的专用 Copilot 配置。它们可以规定特定任务的最佳实践、编码模式和领域知识。

## 场景

Tailspin Toys 希望实现高对比度模式并确保页面无障碍。你将使用无障碍访问自定义智能体指导 Copilot。

## 审查无障碍访问自定义智能体

打开 `.github/agents/accessibility.md`，审查：

- YAML 前置元数据中的 `name` 和 `description`。
- 无障碍网站代码的核心职责。
- 最佳实践和常见陷阱。
- HTML、CSS 和 JavaScript 示例。

## 在 Copilot Chat 中使用自定义智能体

创建 issue `Add high contrast mode to website`，描述需要可切换的高对比度模式，并将设置存储在浏览器 local storage 中。

在 Copilot Chat 中选择 **Accessibility agent** 或通过相应自定义智能体入口运行任务。审查生成的 UI、CSS、ARIA 属性和存储逻辑。

## 总结和后续步骤

自定义智能体可把团队无障碍访问规范固化为可复用流程。接下来监控和引导智能体。

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

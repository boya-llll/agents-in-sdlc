---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 场景

本练习使用 Tailspin Toys 待办事项实现筛选功能，并在 VS Code 中审查实现与测试。

## 运行 Tailspin Toys 网站

按照项目中的开发脚本启动应用，并确认可以在浏览器中访问。若使用 Codespace，请通过端口转发打开网站。

## 使用 Copilot 探索待办事项

在 Copilot Chat 中选择智能体模式，搜索筛选 issue，并让 Copilot 总结需求和验收标准。

## 审查指令文件

再次检查 `.github/copilot-instructions.md` 和相关 `*.instructions.md`，确认编码、测试和文档要求。

## 实现筛选功能

向 Copilot 描述分类和出版商筛选需求，并要求它：

- 使用现有数据访问模式。
- 更新页面和查询参数。
- 处理空结果。
- 添加必要测试。
- 不要修改无关文件。

审查计划、差异和测试结果；满意后创建拉取请求。

## 总结和后续步骤

你已使用智能体模式探索 issue、实现功能并验证结果。接下来使用 Playwright MCP 进行浏览器测试。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/

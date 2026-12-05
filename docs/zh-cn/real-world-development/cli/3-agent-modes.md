---
title: "练习 3 - 智能体模式：Plan 与 Autopilot"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

## 场景

本练习将使用筛选 issue，实现分类和出版商筛选功能，并比较先规划再执行与直接批准执行的工作方式。

## 后台信息

Copilot CLI 支持在执行前制定计划或直接进入自主执行模式。先规划适合需要明确范围、依赖或验证步骤的任务；Autopilot 则适合已充分审查且允许工具自动执行的任务。

## 对话模式

使用 `/model` 和 Copilot 会话控制模式，并在需要时切换 Plan 与自动执行方式。始终检查工具批准范围，不要在不了解目标分支和工作区状态时授权高风险操作。

## 从 issue 开始

使用 GitHub MCP 找到筛选 issue，并让 Copilot 读取其要求。

## 规划筛选功能

请 Copilot 制定实现计划，检查：

- 需要修改哪些组件和数据访问代码。
- 哪些现有测试或页面需要更新。
- 如何验证分类和出版商筛选组合。
- 是否会影响路由、URL 或无障碍访问。

## 批准 Autopilot

审查计划后，可进入 Autopilot，让 Copilot 自动修改、运行检查并报告差异。

## 审查并验证实现

检查生成的差异并运行测试。确认筛选组合、空结果和重置行为符合 issue 要求。

## 总结和后续步骤

你已比较两种智能体模式，并学会先用 Plan 明确范围，再用 Autopilot 执行已审查的计划。继续配置自定义指令。

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/

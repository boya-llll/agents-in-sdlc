---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 场景

团队希望在高对比度模式基础上增加浅色模式。你将监控智能体进度，并在任务运行时提供额外要求。

## 监控 Copilot 的进度

使用 VS Code 或 GitHub 智能体视图查看活动会话、已执行步骤、拉取请求差异和工作状态。

## 引导智能体添加浅色模式

向正在运行的会话发送新的、范围明确的提示：

```plaintext
While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
```

确认 Copilot 已将请求纳入工作计划，并继续审查新的差异。

## 审查工作集

检查修改的文件、工作区状态和测试。确认浅色模式、高对比度模式和用户偏好持久化都符合要求。

## 总结和后续步骤

你已监控并引导智能体会话以调整范围。接下来迭代 Copilot 创建的拉取请求。

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/

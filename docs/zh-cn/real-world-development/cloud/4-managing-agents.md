---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前面的练习让 Copilot 云智能体处理了多个改进用户体验和功能的任务。云智能体虽然异步自主运行，但监控任务仍然很重要。GitHub 上的智能体页面可集中查看所有已打开拉取请求的智能体任务、任务操作，甚至可以引导正在进行的会话。

在本练习中，你将：

- 使用智能体页面监控云智能体任务。
- 引导运行中的会话以请求额外功能。

## 场景

团队已让智能体添加高对比度模式，现在希望同时添加浅色模式。由于这两项功能都涉及页面样式和切换控件，你希望引导智能体在现有工作基础上继续实现浅色模式。

## 查看 Copilot 云智能体任务

1. 打开 [Copilot 智能体页面][agents-page]。
2. 查看任务列表和已分配给 Copilot 的任务，例如更新文档、生成游戏 API 和添加高对比度模式。
3. 选择一个正在运行的任务，审查 Copilot 已执行的操作，例如检出代码、准备环境、设置 MCP 服务器和处理指定任务。

> [!NOTE]
> 列出的具体步骤会因任务状态和 Copilot 所采用的方法而变化。

4. 查看右侧的拉取请求面板，可以进一步监控改动的 PR 和文件。

## 引导云智能体

在添加高对比度模式的任务仍运行时，请它同时添加浅色模式：

1. 选择对应添加高对比度模式的会话。

   ![智能体控制台中的无障碍访问会话](../../../_images/ex6-accessibility-session.png)

2. 等待会话完成环境设置并开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中添加：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面任务中突出显示引导会话对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示。
5. 留意 Copilot 如何确认并将新要求纳入工作流程。

## 总结和后续步骤

智能体页面是监控和引导云智能体任务的控制中心。接下来，将[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

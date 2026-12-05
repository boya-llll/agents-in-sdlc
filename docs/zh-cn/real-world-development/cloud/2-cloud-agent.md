---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多团队都需要处理技术债务，例如未解决的安全问题、需要更新的旧代码，或积压很久但一直没有时间实现的功能请求。GitHub Copilot 云智能体可以异步更新代码和添加功能，并创建供开发者审查的草稿拉取请求。

你将在本练习中探索：

- 为代码生成配置环境。
- 确保操作安全执行。
- 清晰限定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 希望处理两项积压工作：为导出函数补充 TSDoc 注释，以及在游戏详情页显示同类别的相关游戏。云智能体可以在后台处理这些任务，你则可继续专注于其他工作。

## 介绍 GitHub Copilot 云智能体

[GitHub Copilot 云智能体][copilot-agents] 可以在后台执行任务。将 GitHub issue 分配给 Copilot 后，它会创建草稿拉取请求、准备环境并开始工作。任务完成后会在拉取请求中通知你。

## 查看本存储库的指令文件

在分配工作之前，先查看以下文件：

- `.github/copilot-instructions.md`：重点查看 **Code standards** 中的 TypeScript 和 TSDoc 要求。
- `.github/instructions/unit-tests.instructions.md`：注意限定到 `**/*.test.ts` 的 `applyTo` 字段。

分配 **Code lacks documentation** issue 后，请留意拉取请求中的 TSDoc 注释、TypeScript 约定和文件注释头。

## 配置云智能体环境

云智能体使用 [GitHub Actions][github-actions] 准备环境。实验已预配置 `.github/workflows/copilot-setup-steps.yml`，其中会安装 Node.js 和依赖项、Playwright 浏览器，并迁移和填充 SQLite 数据库。

## 添加文档

1. 在 github.com 的新标签页中打开自己的存储库。
2. 选择 **Issues**，然后选择 **New issue**。
3. 选择 **Blank issue**。
4. 将标题设为 `Code lacks documentation`。
5. 描述：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. 创建 issue，然后在右侧选择 **Assign to Copilot**，再选择 **Assign**。
7. 等待几分钟；新拉取请求的标题可能类似于 `[WIP]: Code lacks documentation`。
8. 在拉取请求中选择 **View session**，查看 Copilot 探索代码、制定计划并生成变更的过程。

## 添加相关游戏区域

在同一个存储库中创建第二个 issue：

1. 标题设为 `Show related games on the game details page`。
2. 描述需要包含：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

3. 创建 issue，并将它分配给 Copilot。

## 总结和后续步骤

本练习介绍了如何分配 issue，让 Copilot 异步处理技术债务和新功能。接下来，将使用自定义智能体处理无障碍访问任务。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [云智能体环境配置最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

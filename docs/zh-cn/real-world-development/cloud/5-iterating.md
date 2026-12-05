---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

本实验中，你让 GitHub Copilot 完成了文档、相关游戏功能以及高对比度和浅色模式等多项任务。现在检查代码变更，并在必要时向 Copilot 提供反馈。

## 安全与云智能体

由于云智能体异步运行且不受人工实时监督，GitHub 已设置安全约束：

- Copilot 只能读取存储库，并仅能写入用于生成代码的分支。
- 云智能体在 GitHub Actions 中运行，使用独立的临时环境。
- 任何 GitHub Actions 工作流在运行前都需要人工批准。
- 外部资源访问默认受限，包括 MCP 服务器。

## 审查生成的文档

1. 打开存储库并选择 **Pull Requests**。
2. 打开标题类似 **Add missing documentation** 的拉取请求。

> [!NOTE]
> 如果防火墙限制了 Copilot 对外部资源的访问，拉取请求可能显示相应警告。这是预期行为。必要时可以配置或禁用[云智能体防火墙][agent-firewall]。

3. 在拉取请求中选择 **Files changed**，审查新增的 TSDoc 注释、TypeScript 约定和文件注释头。
4. 确认改动符合预期后，返回 **Conversation**。
5. 如果工作流等待批准，选择 **Approve and run workflows**。

## 向 GitHub Copilot 请求修改

可以在拉取请求的评论或代码行内评论中标记 `@copilot` 来请求修改。例如：

- 在每个代码文件顶部添加说明用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 注释。
- 创建描述 Astro 应用结构的 README。

选择 **View Session** 可观察 Copilot 创建新会话并应用修改。完成后再审查差异，满意后将草稿 PR 转为可审查状态并合并到 `main` 分支。

## 审查相关游戏功能

打开标题类似 **Show related games on the game details page** 的拉取请求，审查实现，并批准等待运行的工作流。如需手动测试，可切换到 Copilot 创建的分支：

```bash
git fetch origin
git checkout <branch-name>
```

## 审查无障碍访问功能

审查标题类似 **Add high contrast mode to website** 的拉取请求，重点检查：

- 模式切换的 UI。
- 使用 local storage 持久化用户偏好。
- 高对比度和浅色模式的 CSS。
- ARIA 标签和键盘导航等无障碍属性。
- 管理模式切换的 JavaScript/TypeScript。

审查后批准工作流，并在 Codespace 中测试切换和页面重新加载后的持久化效果。

## 可选练习：继续委派

可以继续为存储库创建真实 issue 并分配给 Copilot，例如：

- 在游戏详情页添加支持者兴趣表单。
- 为游戏列表实现分页。
- 为数据访问助手添加输入验证和错误处理。

## 总结

你已完成云智能体环境练习：

- 查看了自定义指令及其对 Copilot 输出的影响。
- 将 issue 分配给云智能体并监控异步工作。
- 使用自定义智能体实现无障碍功能。
- 使用智能体页面监控并引导会话。
- 审查并迭代拉取请求。

## 后续步骤

若要继续探索：

- 在自己的存储库中尝试重构或提高测试覆盖率。
- 为其他领域创建自定义智能体。
- 为不同技术栈配置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [配置云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/

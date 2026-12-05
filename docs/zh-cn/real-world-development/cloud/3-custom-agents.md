---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents-concept]是针对开发工作流中特定任务或领域定制的专用 AI 助手。通过在存储库的 `.github/agents` 目录中创建 Markdown 文件，可以为 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识。

自定义智能体由 Markdown 文件定义；文件位于项目的 `.github/agents`，也可以位于全局的 `~/.copilot/agents`。每个文件至少包含 `name` 和 `description` 字段的 YAML 前置元数据，后接定义行为、专业知识和指令的 Markdown 提示。

### 自定义智能体与智能体技能

[自定义智能体和智能体技能][agent-skills-concept]都使用 Markdown 文件指导 AI，但职责不同：**自定义智能体是执行者**，**技能是工具**。自定义智能体拥有独立上下文窗口，可以协调技能乃至其他智能体完成任务。

> [!NOTE]
> 创建自定义智能体没有唯一正确方式。请像对待其他 AI 配置一样，通过测试和迭代找到适合环境和场景的方案。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

你将在本练习中了解：

- 如何定义自定义智能体。
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于让平台对所有用户无障碍可用。设计团队希望提供可切换的高对比度模式。由于无障碍访问非常重要，你将使用自定义智能体实现此功能。

## 审查无障碍访问自定义智能体

本实验已提供无障碍访问自定义智能体。

1. 返回 Codespace 并打开 `.github/agents/accessibility.md`。
2. 查看包含 `name` 和 `description` 字段的 YAML 前置元数据。

> [!CAUTION]
> 自定义智能体必须包含 `name` 和 `description` 前置元数据。

3. 阅读后续章节，了解生成无障碍网站代码时的核心职责、最佳实践、HTML/CSS/JavaScript 示例以及常见陷阱。

## 创建并分配 issue

1. 打开存储库并选择 **Issues**。
2. 选择 **New issue**，再选择 **Blank issue**。
3. 标题设为 `Add high contrast mode to website`。
4. 描述：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. 创建 issue，然后在右侧的分配对话框中选择 **Accessibility agent**。
6. 选择 **Assign**；Copilot 将在后台处理任务。

## 总结和后续步骤

自定义智能体可以把团队的专业知识和标准固化为可复用助手。接下来，从[智能体控制台监控和引导会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [在组织中准备使用自定义智能体][org-custom-agents]

---

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents

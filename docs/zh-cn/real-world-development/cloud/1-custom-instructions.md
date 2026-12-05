---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

上下文对于生成式 AI 非常关键。指令文件用于向 Copilot 提供项目特定背景、编码规范和文档标准，因此它不仅知道要做什么，也知道应当如何完成。

在本练习中，你将：

- 了解存储库级自定义指令和路径限定指令文件如何向 Copilot 提供上下文。
- 在 `.github/copilot-instructions.md` 中添加一项新的存储库级规范。

> [!NOTE]
> 与 VS Code 和 CLI 环境不同，本练习不运行并列的前后提示比较；Copilot 云智能体会在 GitHub issue 上异步工作。稍后审查云智能体创建的拉取请求时，你将看到指令文件的实际影响。

## 指令文件

Tailspin Toys 的开发实践包含以下要求：

- 数据层始终需要单元测试。
- UI 应采用深色模式并保持现代外观。
- 应以 TSDoc 注释的形式为代码添加文档。
- 应在每个文件开头添加说明文件用途的注释块。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它理解编码风格与需求。指令可用于整个存储库，也可用于特定文件类型或任务。

- `.github/copilot-instructions.md` 会随存储库中的每个请求提供给 Copilot，适合存放项目概览、技术栈、全局编码规范等内容。
- `.github/instructions/*.instructions.md` 可用于特定语言、文件类型或任务，并可通过 `applyTo` 前置元数据限定适用范围。

> [!NOTE]
> 在 IDE 中，指令文件用于 Copilot Chat 的代码生成，不用于代码补全或下一处编辑建议。Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级指令和带 `applyTo` 前置元数据的 `*.instructions.md` 文件。

## 探索本项目的自定义指令

打开 `.github/copilot-instructions.md`，查看项目说明、**Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。再打开 `.github/instructions`，了解 Astro、Drizzle 数据层、测试等专用指令。

1. 打开 `.github/copilot-instructions.md`。
2. 查看 **Code standards**，尤其是 TypeScript 约定和 TSDoc 注释要求。
3. 打开 `.github/instructions/unit-tests.instructions.md`，了解它如何通过 `applyTo: "**/*.test.ts"` 限定测试文件范围。
4. 打开 `.github/instructions/drizzle.instructions.md` 并查看底部；指令文件可彼此链接，并指向项目中的示例。

## 添加新的存储库规范

为项目级标准添加 TSDoc 文档要求和文件级注释头。先创建并切换到新分支：

```bash
git checkout -b custom-instructions-cloud
```

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分。
3. 在现有规范后添加：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

## 提交、推送并合并指令更新

云智能体会从 issue 所针对的分支读取指令。提交更改前，应先确认目标分支是 `main`：

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。

> [!TIP]
> 本研讨会也可以直接在 `main` 上提交，但分支步骤更能反映真实项目中的协作流程。

## 总结和后续步骤

你已了解 Copilot 如何从指令文件获取上下文，并在 `.github/copilot-instructions.md` 中添加了新的存储库级标准。接下来，将该标准应用于[练习 2：Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令][copilot-instructions-five-tips]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

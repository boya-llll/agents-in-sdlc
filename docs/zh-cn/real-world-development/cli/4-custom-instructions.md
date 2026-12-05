---
title: "练习 4 - 使用自定义指令引导 Copilot"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

## 场景

Tailspin Toys 希望 Copilot 遵循项目级编码、测试和文档约定。通过指令文件，可把这些约定提供给 Copilot，而无需在每个提示中重复说明。

## 指令文件

- `.github/copilot-instructions.md` 提供存储库级上下文。
- `.github/instructions/*.instructions.md` 可限定到特定文件类型或任务。
- 指令是指导工具，不是敏感信息或凭据的存放位置。

## 探索项目中的指令

打开存储库中的指令文件，了解技术栈、编码标准、测试要求和文档约定。

## 更新指令以符合团队要求

在 `.github/copilot-instructions.md` 中添加项目要求，例如导出函数需要 TSDoc 注释、文件顶部需要说明用途的注释头，以及变更后必须运行现有测试。

提交并推送指令更改后，再让 Copilot 实施后续任务，以验证指令是否生效。

## 使用更新后的指令

请 Copilot 实现一个小改动，并审查是否遵循新指令。确认生成的文件包含项目要求的注释、测试和格式。

## 总结和后续步骤

自定义指令能持续地把项目标准提供给 Copilot。继续使用智能体技能和质量检查。

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

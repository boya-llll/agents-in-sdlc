---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

指令文件用于向 Copilot 提供项目特定的编码规范、文档要求和上下文。

## 指令文件

- `.github/copilot-instructions.md` 是存储库级指令。
- `.github/instructions/*.instructions.md` 可限定到特定任务或文件类型。
- `applyTo` 前置元数据决定指令适用的文件范围。

## 探索项目中的指令

打开 `.github/copilot-instructions.md` 和 `.github/instructions/unit-tests.instructions.md`，了解项目的技术栈、编码标准和测试约定。

## 创建分支

```bash
git checkout -b custom-instructions-vscode
```

## 更新指令前先使用 Copilot Chat

在更新指令之前，向 Copilot Chat 提一个小问题或请求，观察没有新规范时的行为。

## 添加新的存储库规范

在 `.github/copilot-instructions.md` 的 **Code formatting requirements** 下添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存文件后，再次运行相同提示，比较生成结果。

## 提交指令并推送分支

```bash
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards"
git push -u origin custom-instructions-vscode
```

在 GitHub 上创建并合并拉取请求。

## 总结和后续步骤

你已把项目规范写入指令文件，并通过对比观察了 Copilot 的行为变化。继续使用智能体模式实现筛选功能。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/

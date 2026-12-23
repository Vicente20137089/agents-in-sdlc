---
title: "练习 4 - 自定义说明"
description: "为 Copilot CLI 添加项目级说明，以保持一致的实现方式。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

自定义说明可把仓库约定提供给 Copilot。它们适合记录框架规则、测试要求、文件组织方式和代码风格。

## 场景

团队希望 Copilot 在修复 issue 时遵循 Tailspin Toys 的无障碍访问和编码规范。

## 执行

1. 检查仓库中的现有说明文件和贡献指南。
2. 在 `.github/instructions`中添加项目说明，或更新现有说明。
3. 确保说明包含文件范围、要求和禁止事项。
4. 启动新的 Copilot CLI 会话并验证其是否遵循说明。

> [!NOTE]
> 自定义说明应说明做什么，而不是每次都重复完整提示。

## 总结

你已为 Copilot CLI 添加项目上下文，之后的实现和审查将遵循同一套约定。

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

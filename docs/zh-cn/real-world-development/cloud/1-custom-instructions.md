---
title: "练习 1 - 自定义说明"
description: "为 Copilot cloud agent 添加项目级说明。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

自定义说明让 cloud agent 在创建分支、修改代码和打开 pull request 时遵循仓库约定。

## 场景

团队希望所有 cloud agent 修改都遵守 Tailspin Toys 的无障碍访问和编码规范。

## 执行

1. 查看仓库中现有的贡献说明和项目文件。
2. 在 `.github/instructions`中添加或更新说明。
3. 包含适用于特定文件类型的范围、格式和测试要求。
4. 分配一个积压工作 issue，并观察 cloud agent 是否遵循说明。

> [!NOTE]
> 说明应以可执行规则表达；不要重复完整任务提示。

## 总结

cloud agent 现在可以在异步工作过程中使用项目约定作为稳定上下文。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/

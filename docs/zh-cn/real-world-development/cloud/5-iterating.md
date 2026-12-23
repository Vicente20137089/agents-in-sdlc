---
title: "练习 5 - 迭代"
description: "审查 Copilot cloud agent 的结果并迭代修正。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

cloud agent 完成任务后，仍需审查方案、运行测试并对反馈进行迭代。

## 场景

智能体已经创建 pull request，但可能遗漏边界情况或代码审查反馈。

## 执行

1. 审查 pull request 摘要、差异和必需检查。
2. 验证功能是否满足原始 issue，并检查无障碍访问和响应式行为。
3. 在 PR 中请求修正或将具体反馈返回给智能体。
4. 等待更新完成，再次审查差异并运行测试。
5. 确认所有要求满足后，再合并 PR。

> [!WARNING]
> 不要只依赖智能体的报告。合并前应亲自验证关键行为。

## 总结

你已完成一次完整的异步迭代：审查、反馈、修正和验证。

[previous-lesson]: ../4-managing-agents/

---
title: "练习 3 - 使用 MCP 和 Playwright"
description: "连接 Playwright MCP，在浏览器中验证 Copilot 实现。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

MCP 可以让 Copilot Chat 调用外部工具。本练习使用 Playwright MCP 在真实浏览器中测试功能。

## 场景

筛选功能已经实现，但需要验证页面交互、筛选结果和无障碍访问行为。

## 执行

1. 在 VS Code 或仓库配置中启用 Playwright MCP。
2. 启动应用并向 Copilot 提供目标 URL。
3. 请 Copilot 使用浏览器打开页面并执行筛选操作。
4. 检查结果、截图或浏览器日志，并要求修正发现的问题。
5. 重复测试，直到关键流程通过。

> [!CAUTION]
> 浏览器测试可能影响登录状态或提交数据，只使用实验环境中的安全测试内容。

## 总结

你已把浏览器验证连接到 Copilot Chat 工作流，并用实际行为结果指导修正。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/

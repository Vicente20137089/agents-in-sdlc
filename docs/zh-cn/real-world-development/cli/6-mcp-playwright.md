---
title: "练习 6 - 使用 Playwright MCP 测试"
description: "连接 Playwright MCP 服务器，让 Copilot CLI 在浏览器中验证功能。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

MCP 可以让 Copilot 使用外部工具。本练习连接 Playwright MCP，以便在真实浏览器中测试 Tailspin Toys。

## 场景

实现星级评分或筛选功能后，需要验证浏览器中的实际行为，而不只依赖单元测试。

## 执行

1. 在 Copilot CLI 中配置 Playwright MCP 服务器。
2. 向 Copilot 说明要测试的页面、状态和预期结果。
3. 使用浏览器工具打开页面、执行操作并检查结果。
4. 如果发现问题，请要求 Copilot 修正代码并重复测试。

> [!CAUTION]
> 浏览器测试可能包含真实数据或会话状态。只使用实验仓库中的测试账户和内容。

## 总结

你已经使用 Playwright MCP 将浏览器验证纳入 Copilot CLI 工作流。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/

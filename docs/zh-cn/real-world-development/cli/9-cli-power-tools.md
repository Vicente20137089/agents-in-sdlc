---
title: "练习 9 - GitHub Copilot CLI 中的斜杠命令"
description: "了解用于管理上下文、选择模型、共享会话以及可选委托给 cloud agent 的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与优秀的 CLI 工具一样，GitHub Copilot CLI 提供了许多斜杠命令。这些命令可用于高级功能、幕后信息和附加配置。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr`，现在再探索几个实用命令。

在本课中，你将：

- 使用 `/context` 和 `/compact`了解 Copilot 如何管理对话上下文。
- 使用 `/model`查看可用模型。
- 了解 `/share`如何导出或共享会话。
- 探索用于并行工作、工作树以及委托给 cloud agent 的可选命令。

## 场景

核心 CLI 工作流已经完成。下面进一步了解上下文管理、模型切换、会话共享，以及可选的委托给 [Copilot cloud agent][about-cloud-agent]。

## 浏览 Copilot CLI 上下文

处理较大或较复杂的任务时，对话可能达到模型的最大上下文窗口。Copilot CLI 会在必要时自动压缩对话，也可以使用斜杠命令自行查看或压缩。

1. 返回 Codespace；如果尚未打开终端，请在仓库根目录启动 Copilot CLI。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前令牌使用量，以及上下文如何分配给系统说明、工具、消息和剩余空间。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本来较小，结果可能不会有显著变化。

> [!NOTE]
> 上下文窗口填满时，Copilot CLI 会自动压缩上下文。需要自行选择压缩时机时，使用 `/compact`。切换到不相关的任务并希望重新开始时，使用 `/clear`或 `/new`。

## 选择模型

不同模型各有优势，开发人员也可能有不同偏好。Copilot CLI 可以列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及其使用信息。
3. 保留当前模型、选择另一模型，或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队协作和分享经验有助于大家更好地使用 AI 工具。`/share`命令可以将会话导出为 Markdown 或 HTML 文件、创建共享链接或发布 GitHub gist。

1. 输入 `/help`并查看当前安装版本的 `/share`选项。
2. 如果希望共享此会话，请选择适合的目标。例如，使用 `/share file`导出本地 Markdown 文件。
3. 在发送给他人或发布之前，审查导出的内容。会话导出可能包含提示、响应和项目详情。

发布链接或 gist 是可选操作。不要发布团队无意共享的仓库或对话内容。

## 可选：扩展并行范围或委托任务

核心工作坊到此结束。Copilot CLI 还提供适用于大型任务的命令：

- `/fleet`可以将独立子任务分配给多个子智能体并行运行。
- `/worktree`可以为独立任务创建隔离的 Git worktree。
- `/delegate`可以将任务委托给 Copilot cloud agent；它异步工作，并可能创建 pull request。

这些命令是可选的，因为它们可能创建额外工作树或远程任务。尝试前请先创建范围明确的新任务，并通过常规工作流审查结果。如需深入了解异步智能体工作，请继续学习 [cloud agent 工作坊][cloud-workshop]。

## 总结和后续步骤

使用 Copilot CLI 中的斜杠命令可以配置工具、共享会话并查看后台运行情况。在本课中，你：

- 使用 `/context`和 `/compact`了解了 Copilot 如何管理对话上下文。
- 使用 `/model`查看了可用模型。
- 学习了 `/share`如何导出或共享会话。
- 探索了并行工作、worktree 和委托给 cloud agent 的可选命令。

Copilot CLI 中还有更多斜杠命令可供探索。接下来，通过[回顾所学内容][next-lesson]以及相关后续步骤结束本系列。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/

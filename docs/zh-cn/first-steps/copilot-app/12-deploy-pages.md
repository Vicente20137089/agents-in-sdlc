---
title: "练习 12 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot 应用配置 Pages 工作流，审查其 pull request，并验证正在运行的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 为 Space Quiz 提供公开访问地址。Copilot 可以准备工作流并指导部署，但你仍需负责审查变更并确认网站已上线。

在本课中，你将：

- 要求 Copilot 配置 GitHub Pages 部署。
- 合并前审查工作流和 pull request。
- 跟踪部署并验证已发布的网站。

## 场景

Space Quiz 已经位于 GitHub 仓库中，但仍需要一种简单的方式供大家体验。使用 GitHub Pages 发布这个单文件网站，可以通过公开 URL 访问，无需添加服务器或运行时依赖。

## 请 Copilot 准备部署

> [!WARNING]
> 创建 pull request 可以提交并推送代码。在发送下面的提示前，请审查批准设置和目标仓库。如果选择了 **批准全部**，可能不会再收到单独的确认提示。

在 `space-quiz` 的 Copilot 应用会话中发送以下提示：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审查工作流和 pull request

1. 确认只在仓库尚未存在 README 时才添加 README。
2. 审查 pull request 中的变更，包括工作流的构建和部署步骤、触发器及权限。
3. 确认工作流从默认分支部署，而不是从尚未合并的 pull request 部署。
4. 请求必要的修正并审查更新后的差异。授权合并前，请等待必需的 pull request 检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示授权智能体合并已审查的 pull request、更改仓库的 Pages 设置并发布网站。只有完成审查并确认仓库与 pull request 后才发送此提示。批准设置可能允许这些操作，而无需再次确认。

将 `<PR_NUMBER>` 替换为你审查的 pull request 编号，然后发送这个独立提示：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段图：已合并的 space-quiz pull request；成功运行的 GitHub Actions Deploy website，其中包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及位于 yourname.github.io/space-quiz/ 的在线 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions 部署运行，直到其成功完成。
2. 打开报告的 URL，并确认 Space Quiz 已加载。

如果智能体无法启用 Pages 或合并 pull request，请按它提供的具体说明操作。在部署成功且在线网站可加载之前，不要认为任务已经完成。

## 总结和后续步骤

你的 Space Quiz 现在已作为网站上线，并且你已亲自验证部署，而不是只依赖智能体的报告。继续学习[练习 13：回顾与后续步骤][next-lesson]。

[next-lesson]: ../13-review/

---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要准备好环境。你将创建 Tailspin Toys 仓库的副本、启动用于工作的 [codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 已正常运行。

## 设置实验仓库

要创建用于编写代码的仓库副本，请基于[模板][template-repository]创建实例。新实例包含实验所需的全部文件。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template** 按钮，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 主持的活动，请遵循导师提供的说明。否则，请在你有权限使用 GitHub Copilot 的组织中创建新仓库。

    ![仓库模板设置输入](../../../_images/ex0-repository-settings.png)

4. 记下创建的仓库路径（**organization-or-user-name/repository-name**），后续练习会用到。

> [!NOTE]
> **积压工作已准备就绪**
>
> 从模板创建仓库时，系统会自动创建一个包含 GitHub issue 的积压工作。整个工作坊都将围绕这些 issue 展开，无需自行创建。

## 创建 codespace

接下来使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces]是一种基于云的开发环境，可以直接在浏览器中编写、运行和调试代码，并支持多种编程语言、扩展和工具。

1. 打开新创建的仓库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 选项卡，再选择 **+** 按钮创建 codespace。

    ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

创建通常需要几分钟。等待期间可以了解 GitHub Copilot 的其他功能。

> [!CAUTION]
> 后续练习会返回此 codespace。目前请在浏览器标签页中保持它处于打开状态。

> [!NOTE]
> 本工作坊可以在 codespace 或本地 [dev container][dev-containers]中运行。两者都会确保环境具备顺畅体验所需的先决条件。如果希望本地运行，请在 VS Code 中打开克隆的仓库，并在提示时选择 **Reopen in Container**；VS Code 会构建与 codespace 相同的 dev container。

## 使用 GitHub Copilot Chat 和智能体模式

要使用 GitHub Copilot Chat 的智能体模式，需要在 IDE 中安装 GitHub Copilot Chat 扩展。如果你使用 GitHub Codespace，该扩展通常已预装。

> [!TIP]
> 如果尚未安装扩展，请从 [Visual Studio Code Marketplace][copilot-chat-extension]安装。也可以打开扩展视图，搜索 **GitHub Copilot Chat**，然后选择 **Install**。

安装后可能需要使用 GitHub 账户进行身份验证。

1. 返回 codespace。
2. 如果编辑器右侧未显示 Copilot Chat，请选择 codespace 顶部的 **Copilot Chat** 图标。
3. 在 Copilot Chat 窗口中输入 "Hello world"，然后按 Enter。
4. 如果尚未身份验证，系统会提示登录 GitHub 账户；按照说明完成身份验证。

    ![Copilot Chat 身份验证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 身份验证后，Copilot Chat 窗口应会出现。

## 总结

恭喜，你已经创建了实验仓库副本，并开始创建用于编写代码的 codespace。

## 下一步

继续学习[练习 1：自定义说明][next-lesson]，向 Copilot 介绍项目的约定。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建仓库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/

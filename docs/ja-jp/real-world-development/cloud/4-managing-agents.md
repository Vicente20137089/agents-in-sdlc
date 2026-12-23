---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、Copilot cloud agent に UX の改善と機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。たとえば、GitHub.com の[エージェント ページ][agents-page]を使えます。この mission control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行中のセッションで行われた操作を確認し、作業中のエージェントに指示を追加することもできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

高コントラスト モードを作成するようエージェントに依頼した後、チームはライト モードも追加するとよいと気付きました。サイトのスタイル更新と切り替え機能をすでに作業中なので、これも含めるのが合理的です。高コントラストに加えてライト モードも追加するよう、エージェントの作業に指示を追加します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインのタスクリストを確認します。割り当てた次のタスクなどが表示されます。
   - コードのドキュメントを更新する。
   - ゲーム変更用 API を作成する。
   - Web サイトに高コントラスト モードを追加する。
3. 実行中のタスクを 1 つ選択します。Copilot が実施した次のような作業を確認します。
   - リポジトリからコードをチェックアウトする。
   - Copilot の作業環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するための作業を行う。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や実装方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを確認し、追加で監視できます。

## Cloud agent に指示を追加する

実行中のタスクを確認したので、高コントラスト モードの作業中にライト モードの切り替えも追加するよう Copilot に依頼します。

1. 高コントラスト モードを追加するセッションを選択します。タイトルは Copilot が付けた名前や作業状態によって異なります。

    ![mission control にあるアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot の作業中にセッションへ指示を追加するダイアログが強調表示されたエージェント ページ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に含めることを確認します。

## Copilot に作業を続けてもらう

前回と同様、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中のステップが終わると、新しい依頼が作業に含まれます。

この処理にも数分かかります。その間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは Copilot agents ページを確認しました。これは GitHub Copilot cloud agent のタスクを監視し、案内する中心的な場所です。mission control では、実行中や完了したタスクを追跡し、実行内容をレビューして、進行中のタスクの範囲やガイダンスを調整できます。

次のことを確認しました。

- mission control とエージェント ページで cloud agent のタスクを監視しました。
- 進行中のセッションに依頼を追加し、機能を増やしました。

Copilot がアクセシビリティ機能を実装する間、次は Copilot が作成した[プルリクエストを改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

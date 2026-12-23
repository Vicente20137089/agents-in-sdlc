---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

技術的負債に悩む組織は少なくありません。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。これにより、手間のかかるタスクを任せて開発を加速し、より重要な作業に集中できます。

Copilot cloud agent を使って、次のことを学びます。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 明確な範囲の issue が重要な理由を理解する。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には対処したい技術的負債があります。最初のサイトを作成した開発者がコードのドキュメントを残しておらず、改善が必要です。最初の作業として、アプリケーションのすべてのエクスポート関数に TSDoc のドキュメント コメントを追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに同じカテゴリのほかのゲームを表示し、利用者がさらに閲覧できるようにします。洗練された実装はまだ必要なく、受け入れテストで UX を試せる程度で十分です。現在はブロッカーですが、ほかに優先度の高い issue があります。

このような作業は優先順位が下がりやすく、Copilot cloud agent に任せるのに適しています。cloud agent が非同期に作業している間、開発者は別のタスクに取り組み、後から結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業できます。たとえば、[GitHub issue を Copilot に割り当てる][assign-issue]方法があります。割り当てると Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境を用意して、タスクに着手します。作業中でも完了後でも Copilot のセッションを確認できます。解決案のレビュー準備ができると、プルリクエストで通知されます。

## 適切な範囲の指示が重要

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。単純に見える操作にも、掘り下げると複雑さがあります。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に作業し、学び、試し、適応させます。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

前の演習では、カスタム命令と Copilot の動作への影響を確認しました。カスタム命令を扱う演習をすでに完了していれば、`.github/copilot-instructions.md` が機能する様子を見ています。まだの場合は、cloud agent に作業を割り当てる前に、このリポジトリに含まれる命令ファイルを読み取り専用で確認してください。

リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — TypeScript の規約と TSDoc のドキュメント コメントに関する **Code standards** を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter を確認します。この命令は `**/*.test.ts` に適用されます。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てるとき、生成されるプルリクエストで、これらの命令ファイルから TSDoc コメント、TypeScript 規約、ファイル ヘッダーが適用されているか確認します。後の演習で PR をレビューするときに、もう一度取り上げます。

## Copilot cloud agent の開発環境をセットアップする

コードの作成には、通常、特定の環境とセットアップ用スクリプトが必要です。Copilot にタスクを割り当てる場合も同様で、cloud agent はソフトウェア エンジニアのように作業します。

Cloud agent は GitHub Actions を使って作業環境を準備します。`.github/workflows/copilot-setup-steps.yml` に専用の[セットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に必要なツールや依存関係をインストールできます。ラボの流れを簡単にして学習機会を提供するため、このリポジトリでは事前に構成済みです。Node.js、プロジェクト依存関係、エンドツーエンド テスト用のブラウザー バイナリ、単一 Astro アプリ用に移行とシードが済んだ SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な手順に対して可能な限り低い権限を設定します。Copilot は操作用の独自トークンを受け取ります。
    permissions:
      # セットアップ中に依存関係のインストールなどでリポジトリをクローンする場合は、`contents: read` 権限が必要です。クローンしない場合は、セットアップ完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ — Node.js (アプリ全体は Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用のデータを用意するため、ローカル SQLite データベースを移行してシードします。
      - name: Set up the database
        run: npm run db:setup
```

このファイルは一般的な GitHub Actions ワークフローと同じように見えますが、いくつか重要な点があります。

- `copilot-setup-steps` という単一のジョブがあります。Copilot が PR に取り組む前に、GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使っているため、Copilot が実行するのを待たずに、リポジトリの **Actions** タブから手動でワークフローを実行できます。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、多くのプロジェクトでは情報が古かったり、まったくなかったりします。この技術的負債が放置されると、生産性が低下し、コードベースの保守や新しい開発者の受け入れが難しくなります。Copilot はドキュメント作成が得意なため、cloud agent に依頼するのに適した issue です。バックグラウンドで必要なドキュメントを作成してもらい、後の演習で結果を確認します。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して issue 作成ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

    ![issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。新しい PR が表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が todo リストを作成したことを確認します。

> [!NOTE]
> Copilot が PR に todo リストを表示するまで数分かかることがあります。Copilot は環境を準備し (先ほど説明したワークフローを実行し)、プロジェクトを分析して、問題への最適な対処方法を決めています。

13. todo リストと、実行予定のタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が issue の作業を始めたことを示す更新を探します。
15. **View session** ボタンを選択します。

    ![Copilot のセッション表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された状態が表示されない場合は、ウィンドウを更新してください。

16. 実行中のセッションを確認します。Copilot がコードを調べて状態を理解し、計画を考えて、コードを作成する様子を確認できます。

この処理には数分かかることがあります。Copilot cloud agent の主な目的は、作業を非同期で行い、ほかのタスクに集中できるようにすることです。別の作業を cloud agent に割り当てた後、アプリケーションに機能を追加するコードを作成して、この利点を活用します。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点のひとつは、作業を分けて、あなたが一方のタスクに取り組む間に別の作業を進めてもらえることです。デザイン チームが求めている関連ゲーム セクションは、長時間かからないかもしれません。それでも、ほかの作業に使える時間です。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して issue 作成ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

    ![issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、issue の最初のコメントに 👀 が表示されます。Copilot が作業を始めた合図です。

![Copilot が作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同じように作業するため、常時監視する必要はありません。完了後にレビューすればよいのです。次はカスタム エージェントの作成と使用を確認します。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。cloud agent に issue を割り当てると、非同期に処理できます。技術的負債への対処、新機能の作成、別のフレームワークからのコード移行などを依頼できます。

次のことを確認しました。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 明確な範囲の issue が重要な理由を理解する。
- issue を Copilot に割り当てる。

Cloud agent がバックグラウンドで作業する間、カスタム エージェントの作成と使用に取り組みます。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで扱ったカスタム命令にも対応しています。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

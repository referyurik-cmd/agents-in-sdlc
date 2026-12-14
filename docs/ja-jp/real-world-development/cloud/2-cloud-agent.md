---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: カスタム指示][previous-lesson]

多くの組織では、解決されていないセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残っている機能リクエストなど、技術的負債への対応が課題です。GitHub Copilot cloud agent は、コードの更新や機能の追加などのタスクを自律的に実行します。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。時間のかかる作業を任せることで、開発を加速し、より重要な作業に集中できます。

この演習では、Copilot cloud agent を使って次のことを行います。

- コード生成環境をカスタマイズします。
- 操作が安全に行われるようにします。
- 範囲を明確に定めた Issue の重要性を確認します。
- Issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。初期サイトを作成した担当者はドキュメントをほとんど残しませんでした。まず、アプリケーションのエクスポート関数すべてに TSDoc doc comment を追加します。

さらに、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリーの別のゲームを表示する関連ゲームのセクションを追加します。まずは UX の受け入れテストに使える簡単な実装が必要です。これは現在のブロッカーですが、優先度の高い別の Issue もあります。

どちらも優先順位が下がりやすいタスクです。Copilot cloud agent に割り当てれば、開発者が別の作業をしている間に非同期で処理され、後から結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業できます。たとえば、[GitHub Issue を Copilot に割り当て][assign-issue]ます。割り当てると、Copilot は進捗を追跡するドラフトプルリクエストを作成し、環境を設定して作業を始めます。作業中でも完了後でもセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確に定めた指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、細部を確認すると複雑なことがあります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を明確にしてください。AI ペアプログラマーとして扱い、段階的に作業し、学び、試し、状況に応じて調整します。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、Copilot をガイドするカスタム指示を確認しました。まだ確認していない場合は、cloud agent に作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み、後でその影響を確認できるようにします。

GitHub の Web UI または起動済みの Codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクションを確認します。特に TypeScript の規約と TSDoc doc comment の要件に注目してください。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter が、指示の適用先を `**/*.test.ts` に限定していることを確認します。

次のセクションで **Code lacks documentation** Issue を cloud agent に割り当てます。生成された PR で TSDoc、TypeScript の規約、コメントヘッダーを確認してください。これらの指示ファイルが反映されています。後の演習で PR をレビューするときにも確認します。

## Copilot cloud agent の開発環境を準備する

誰が作業する場合でも、コードの作成には環境の準備やセットアップスクリプトが必要です。Copilot にタスクを割り当てる場合も同様です。

Cloud agent は [GitHub Actions][github-actions] を使って作業環境を構築します。`.github/workflows/copilot-setup-steps.yml` に設定する[セットアップワークフロー][setup-workflow]で必要な開発ツールや依存関係をインストールできます。このラボでは、Node.js、プロジェクトの依存関係、E2E テスト用のブラウザーバイナリ、単一 Astro アプリ用にマイグレーションとシードを行った SQLite データベースを利用できるよう、事前に設定されています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限を設定します。Copilot の操作には専用トークンが使われます。
    permissions:
      # 依存関係のインストールなどでセットアップ手順内にリポジトリを clone する場合は、`contents: read` 権限が必要です。clone しない場合は、手順の完了後に Copilot が自動的に clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (現在、アプリ全体は Astro + Drizzle/libSQL で構成されています)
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

      # ビルドとテスト用のデータを用意するため、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

このファイルは一般的な GitHub Actions ワークフローに似ていますが、いくつか重要な点があります。

- `copilot-setup-steps` という 1 つのジョブがあり、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、Copilot の実行を待たずにリポジトリの **Actions** タブからワークフローを手動実行し、正常に動くかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古かったり、まったくなかったりするプロジェクトは少なくありません。保守や新しい開発者の参加が難しくなる技術的負債です。Copilot はドキュメント作成を支援できるため、cloud agent に割り当てるのに適した Issue です。エージェントはバックグラウンドでドキュメントを追加します。後の演習で結果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択して割り当てダイアログを開きます。

   ![Issue を Copilot に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルのプルリクエスト (PR) を開きます。表示されない場合は少し待ってからブラウザーを更新します。
12. 数分後、Copilot が TODO リストを作成します。

> [!NOTE]
> TODO リストが PR に表示されるまで数分かかる場合があります。Copilot は環境を作成し、前述のワークフローを実行し、プロジェクトを分析して、作業方法を検討しています。

13. TODO リストを読み、実行予定の作業を確認します。
14. PR のタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** を選択します。

   ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するため、ブラウザーのウィンドウを更新する必要がある場合があります。

16. ライブセッションをスクロールし、Copilot がコードを調査して状態を把握し、計画を考え、コードを作成する様子を確認します。

この処理には数分かかる場合があります。Copilot cloud agent の利点は非同期で作業できることです。ここではもう 1 つのタスクを割り当て、同時にアプリケーションの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent を使うと、作業を分けて、別のタスクに集中できます。デザインチーム向けの関連ゲームの追加に時間がかからないとしても、その時間をほかの作業に使えます。cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue**、次に **Blank issue** を選択します。
4. **Title** に `Show related games on the game details page` と入力します。
5. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

6. **Create** を選択して Issue を作成します。
7. 右側にある **Assign to Copilot** を選択して割り当てダイアログを開き、**Assign** を選択します。

   ![Issue を Copilot に割り当てる画面](../../../_images/shared-assign-copilot.png)

まもなく、Issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことが分かります。

![目の絵文字で Issue の作業中を示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェアエンジニアのように作業するため、常時監視する必要はありません。完了後に結果をレビューします。次はカスタムエージェントを作成して使います。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使って、Issue を非同期で処理するよう依頼できることを学びました。技術的負債の解消、新機能の作成、フレームワーク間のコード移行などを任せられます。

この演習では、次のことを行いました。

- コード生成環境をカスタマイズしました。
- 操作が安全に行われるようにしました。
- 範囲を明確に定めた Issue の重要性を確認しました。
- Issue を Copilot に割り当てました。

Cloud agent がバックグラウンドで作業している間に、次はカスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバー][cloud-agent-mcp]と、前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

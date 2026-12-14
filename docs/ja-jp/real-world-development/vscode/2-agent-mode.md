---
title: "演習 2 - Copilot エージェントモードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな更新でも、複数のファイル変更やテスト実行が必要になることがあります。必要なファイルを探し、変更し、テストし、問題を修正する作業を繰り返すのは大変です。そこで役立つのが Copilot エージェントモードです。

エージェントモードは IDE 内でより自律的に作業します。プロジェクトを調べ、必要なファイルを特定して変更し、テストなどのタスクを実行し、見つかった問題を自動的に修正します。ここでは、エージェントモードでサイトに機能を追加します。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる利用方法を想定しています。エージェントモードは IDE 内で対話しながら短いサイクルで作業します。Cloud agent は Issue とプルリクエストを通じてやり取りする、非同期のチームメンバーのように動作します。

この演習では、次のことを学びます。

- Copilot エージェントモードがプロジェクトを調べ、関連ファイルを見つけ、複数ファイルを連携して変更する方法。
- UI とデータレイヤーにまたがる新機能を実装する方法。
- 生成された変更とテストを、コードベースにマージする前にレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリーとパブリッシャーで絞り込めるようにします。前の演習では publishers helper を追加しました。次は Copilot エージェントモードで、残りのデータレイヤー、UI、テストを仕上げます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。サイトは開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームで、ゲームの一覧と詳細を表示します。単一の Astro アプリで、ビルド時に静的 HTML を生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接検索します。別のバックエンド API やクライアント UI フレームワークはありません。再利用可能なデータアクセス helper は `src/lib/` にあり、対話機能には標準 DOM API を使う小さな Astro `<script>` を使用します。

### Web サイトを起動する

1. 前の演習から `main` に戻っている Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) でターミナルを開きます。
3. 絞り込み機能用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドでサイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルで <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら `http://localhost:4321` を選択してサイトを開きます。Codespace の localhost URL は `https://<your-codespace-name>-4321.app.github.dev/` に自動転送されます。

### サイトを確認する

- **ホームページ**には、ボードゲームの名前、画像、説明が一覧表示されます。
- **ゲーム詳細ページ**では、ゲームを選択すると名前、説明、パブリッシャー、カテゴリーなどの情報を確認できます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な手順で説明します。

テンプレートからプロジェクトを作成すると、Issue のバックログが自動的に用意されています。Copilot に項目を表示してもらいましょう。

1. Chat ビューのエージェント選択から **Agent** を選択します。

   ![Chat ビューのエージェント選択を示す画面。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨しているわけではありません。ワークショップ作成時に Claude Sonnet 4.5 を使ったため、手順に含めています。提案の一貫性を高めることが目的ですが、LLM の動作は確率的なので、例と異なる提案が出ることがあります。これは通常の動作です。

> [!NOTE]
> LLM の動作は確率的なため、Copilot が異なる MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを送信して、バックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. Copilot が作成した一覧と優先順位を確認します。

## 指示ファイルを確認する

コード生成を依頼する前に、作業のコンテキストを Copilot に渡す指示ファイルを確認します。Web サイトの機能追加方法を説明する [UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. アーキテクチャの概要、コンポーネント設計、テスト容易性、アクセシビリティの原則、Astro、Tailwind CSS、Drizzle などの個別指示へのリンクを確認します。

> [!TIP]
> 指示ファイルから、ほかの指示ファイルやプロジェクトのファイルを参照できます。パスは指示ファイルからの相対パスです。指示を再利用し、大きな内容を管理しやすい単位に分け、コード生成の例を提供できます。

## 絞り込み機能を実装する

絞り込みには、データレイヤー (`src/lib/`) のロジック、動作を確認するテスト、ゲーム一覧ページの UI が必要です。エージェントモードに実装を依頼します。

1. 現在の Copilot 会話を続けるか、**New Chat** で新しく開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択します。

   ![UI 指示ファイルの選択例を示す画面](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューで **Agent** が選択されていることを確認します。
4. モデルが **Claude Sonnet 4.5** であることを確認します。
5. 次のプロンプトを使い、バックログの関連 Issue に基づいて実装を依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がデータレイヤー、UI、テストの関連ファイルを探して変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクトのファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイル変更、テストを実行するため、数分かかることがあります。作業中、エディターに **Keep** と **Undo** が表示される場合があります。完了するまでは選択しないでください。終了すると、すべての変更に対して選択肢が表示されます。

7. Copilot から求められたら **Continue** を選択してテストを実行します。

   ![Chat でテスト実行の確認を求める画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に停止したり、テストが失敗したりしても問題ありません。Copilot はタスクを完了し、エラーがなくなるまでコード生成とテストを繰り返します。
9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新機能を確認します。
11. 動作とコードを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

Copilot エージェントモードで Tailspin Toys のサイトに機能を追加しました。この演習では、次のことを学びました。

- UI とデータレイヤーにまたがる新機能の実装方法。
- プロジェクトの調査、関連ファイルの特定、複数ファイルを連携した変更の方法。
- 生成された変更とテストをレビューする方法。

次は [Playwright MCP サーバーで機能をテスト][next-lesson]し、プルリクエストを作成します。

### ボーナス演習 - ページネーションを実装する

ゲームの一覧が増えるとページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションの実装を依頼します。

- 既存の指示ファイルを使うなど、プロジェクトのプラクティスに従います。
- ユーザーがページサイズを選べるようにするか、値を固定するかを検討します。
- 希望する実装に必要なガイダンスをプロンプトに含めます。
- 必要に応じて Copilot に変更を依頼し、コンテキストを追加します。これは通常の進め方です。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

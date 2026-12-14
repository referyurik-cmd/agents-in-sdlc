---
title: "演習 5 - GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントの管理][previous-lesson]

## 作業をレビューする

このラボでは、ユーザー体験を改善して機能を追加する複数のタスクで GitHub Copilot を使いました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能、高コントラストとライトモードの切り替えを含むアクセシビリティ機能を依頼しました。変更を確認し、必要なら Copilot にフィードバックを送って改善しましょう。

### シナリオ

生成 AI を利用しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って作業します。チームのレビューを有効にする前に、Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ無人でタスクを実行するため、安全性を保つ制約があります。

- Copilot はリポジトリへの読み取りアクセスを持ち、書き込みは自分の作業用ブランチに限られます。
- Cloud agent は GitHub Actions 内に一時的な独立環境を作成して実行されます。
- GitHub Actions のワークフローは、人間が承認してから実行されます。
- MCP サーバーを含む[外部リソースへのアクセスは、既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、Copilot cloud agent が作成したコードへのドキュメント追加 PR を、GitHub.com の標準的な PR インターフェイスで確認します。

> [!NOTE]
> PR に GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。MCP サーバーへのアクセスなど、Copilot の外部リソースへのアクセスは既定で制限されているため、これは**想定どおり**です。必要であれば、[Copilot cloud agent のファイアウォール][agent-firewall]を設定または無効化できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択します。
3. **Add missing documentation** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。完了するまで待ちます。数分かかる場合があります。

4. PR の準備ができたら **Files changed** タブを選択して変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しい TSDoc doc comment など、更新されたコードとドキュメントを確認します。具体的な変更内容は異なります。演習 2 で確認した指示ファイルによる TSDoc、TypeScript の規約、コメントヘッダーに注目してください。
6. レビュー後、**Conversation** タブに戻って下にスクロールします。
7. ワークフローの承認待ちを示す表示を探します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. ワークフローが PR のチェックに追加されます。単一 Astro アプリのプロジェクトチェックが成功することを確認します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

PR で Copilot とやり取りすることもできます。チームメンバーと同じように PR のコメントやコードのインラインコメントで Copilot をタグ付けできます。Copilot はコメントを確認し、対応する別のセッションを開始します。結果は一意ではないため、必ずしも同じプロンプトにはなりません。依頼できる変更の例を示します。

- 各コードファイルの先頭に、内容を説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc doc comment を追加する。
- Astro アプリの構成を説明する README を作成する。

1. 上記の例などを使い、PR に **@copilot** をタグ付けしてドキュメントの変更を依頼します。
2. **View Session** を選択し、Copilot が作業する様子を確認します。Copilot は更新用の新しいセッションを開始します。
3. **Back to pull request** を選択すると PR に戻れます。

   ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、新しい commit が PR に追加されます。
5. **Files changed** タブで変更をレビューします。

納得するまで反復できます。問題がなければ、ドラフト PR をレビュー可能な状態にして `main` にマージします。

![Convert PR to ready](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページへの関連ゲーム表示を依頼した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などの PR を選択します。
4. **Files changed** タブで生成されたコードを確認します。
5. 変更をレビューしたら **Conversation** タブに戻り、下にスクロールします。
6. ワークフローの承認待ちを示す表示を探します。
7. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR のチェックにワークフローが追加されることを確認します。単一 Astro アプリのチェックが成功するまで待ちます。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動テストできます。`<branch-name>` を Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot が関連ゲーム機能を実装しました。必要なら、表示するゲームの数やコメントヘッダーと TSDoc の追加など、Copilot に変更を依頼できます。この Issue はカスタム指示を更新する**前**に割り当てたため、その点も確認してください。ほかの PR と同様に、**Conversation** タブでコメントを追加すると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、カスタムアクセシビリティエージェントが実装した機能を確認します。この PR には、演習 3 で依頼した高コントラストモードと、演習 4 で追加依頼したライトモードが含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR に **[WIP]** が含まれます。完了するまで待ちます。

4. **Files changed** タブを選択してコードをレビューします。
5. 次の点に注意して実装を確認します。
   - モード切り替え用の UI コンポーネント
   - ユーザー設定を保存する local storage
   - 高コントラストとライトモードの CSS / スタイル変更
   - ARIA ラベルやキーボード操作などのアクセシビリティ属性
   - モード切り替えを管理する JavaScript / TypeScript
6. 変更をレビューしたら **Conversation** タブに戻って下にスクロールします。
7. ワークフローの承認待ちを示す表示を探します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェックにワークフローが追加され、単一 Astro アプリのチェックが成功することを確認します。
10. **任意:** Codespace で Copilot が作成したブランチに切り替え、機能を手動テストできます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   アプリを起動し、ページを再読み込みしても設定が保持されることを含め、高コントラストとライトモードの切り替えをブラウザーで試します。

アクセシビリティエージェントが、アクセシビリティのベストプラクティスに沿って Copilot の作業をガイドしたことを確認します。懸念や改善点があれば、ほかの PR と同様にコメントで **@copilot** に更新を依頼できます。

## オプションの演習 — 委任を続ける

Cloud agent は、バックログの実際の項目を任せて別の作業に集中するときに役立ちます。いくつか Issue を作成して Copilot に割り当て、実践してみましょう。

- ゲーム詳細ページに支援者向けの関心フォームを作る。
- ゲーム一覧ページにページネーションを追加する。
- データアクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent のハーネスを完了しました。これらのレッスンでは、次のことを行いました。

- リポジトリに含まれるカスタム指示ファイルを確認し、cloud agent の出力への影響を確認しました。
- Issue を Copilot cloud agent に割り当て、環境のセットアップ、計画、非同期の実行を確認しました。
- アクセシビリティ用のカスタムエージェントを作成して使い、高コントラストとライトモードを追加しました。
- Copilot agents ページを Mission control として使い、実行中のアクセシビリティセッションを監視してガイドしました。
- `@copilot` に変更を依頼し、ワークフローを承認して、cloud agent のプルリクエストをレビュー、改善しました。

## レビューと次のステップ

Cloud agent のハーネスが完了しました。さらに学ぶ場合は、ほかのハーネスも活用してください。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE 内で Copilot Chat のエージェントモードと MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` を使い、ターミナルから 2 つの変更をレビューして納品します。

自分のリポジトリでは、次のことも試せます。

- リファクタリングやテストカバレッジの Issue を cloud agent に割り当てる。
- 別の分野向けのカスタムエージェントを作成する。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/

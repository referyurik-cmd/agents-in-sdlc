---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、Copilot cloud agent にユーザー体験の改善や機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、進行状況を監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の[エージェントページ][agents-page]など、さまざまなツールで管理できます。ここでは、開いているプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。実行内容を調べ、進行中のセッションに追加の指示を出せます。

この演習では、次のことを行います。

- エージェントページで cloud agent のタスクを監視します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

高コントラストモードを依頼した後、チームはライトモードも同時に追加することにしました。サイトのスタイルと切り替え機能を変更しているため、同じ作業に含めるのが合理的です。高コントラストだけでなくライトモードも追加するよう、エージェントに指示します。

## Copilot cloud agent のタスクを確認する

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メインペインと左ペインのタスクリストを確認します。たとえば、コードのドキュメント追加、ゲームを変更する API の生成、Web サイトへの高コントラストモード追加などのタスクが表示されます。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。リポジトリのチェックアウト、環境の作成、MCP サーバーの設定、タスクを完了するための作業などが表示されます。

> [!NOTE]
> 表示される手順は、作業の進行状況や Copilot が選んだ方法によって異なります。

4. 右側に表示される PR ペインで、PR と変更ファイルを確認します。

## Cloud agent に追加の指示を出す

現在実行中のタスクを確認したので、高コントラストモードの作業中にライトモードの切り替えも追加するよう依頼します。

1. 高コントラストモード追加のセッションを選択します。タイトルは Copilot が付けた名前や進捗によって異なります。

   ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セッションがセットアップを終えて作業を始めるまで数分待ちます。作業開始後は、実行中を示すメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot の実行中タスクと追加指示ダイアログを示す画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が指示を受け取り、作業計画に追加することを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクに取り組みます。メッセージを送信したときに実行中だった手順を終えた後、新しい依頼を作業に含めます。

処理には数分かかります。その間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot agents ページを使い、GitHub Copilot cloud agent のタスクを監視してガイドしました。この Mission control では、実行中および完了したタスクを追跡し、作業内容をレビューして、進行中のタスクに追加の指示を出せます。

この演習では、次のことを行いました。

- Mission control とエージェントページで cloud agent のタスクを監視しました。
- 進行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、次は[Copilot が作成したプルリクエストを反復して改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

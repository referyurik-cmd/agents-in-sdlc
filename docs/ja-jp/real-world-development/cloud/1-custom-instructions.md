---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[指示ファイル][instruction-files]を使うと、コードに何を求めるかだけでなく、どのように作るかも Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス単位の指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に渡る方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここでは指示の更新前後でプロンプトを比較しません。Copilot cloud agent は GitHub Issue に対して非同期で作業するため、影響をリアルタイムで比較しにくいためです。このハーネスの後半で、cloud agent が作成したプルリクエストをレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- データレイヤーには常に単体テストが必要です。
- UI はダークモードで、モダンな印象にします。
- コード内のドキュメントには TSDoc の doc comment を使います。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使い、これらのプラクティスに沿って作業するために必要な情報を Copilot に渡します。

### カスタム指示

カスタム指示を使うと、コーディングスタイルや要件を Copilot に伝えられます。好みのコーディング規約、ライブラリ、追加したいコメントの種類などを指定できます。リポジトリ全体に適用する指示も、特定のファイル種別に適用する指示も作成できます。

指示ファイルには 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送信される単一の指示ファイルです。技術スタック、作成中のものの概要、ベストプラクティスなど、ほとんどの Chat や CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けの指示ファイルです。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストの追加などに使えます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準の指示ファイル][custom-instructions-support]もサポートしています。

### 指示ファイルを管理するためのベストプラクティス

サンプルプロジェクトの例から、指示ファイルの代表的な使い方を確認できます。

- `copilot-instructions.md` には、プロジェクトの説明、構成、全体に適用する標準など、プロジェクトレベルの指針を記載します。
- `*.instructions.md` は、単体テスト、Astro コンポーネント、データレイヤーなどのファイル種別や、特定のタスク向けに使います。
- 明確な自然言語で指示し、望ましいコードと望ましくないコードの例を示します。

指示ファイルの作成方法や AI の使い方に唯一の正解はありません。実際に試し、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な指示ファイルを用意します。このプロジェクトには [UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けの例があります。
>
> Copilot に指示ファイルを作成させることもできます。VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、各環境で方法は異なります。
>
> テンプレートや出発点には、指示ファイル、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

リポジトリには、中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。GitHub の Web UI または Codespace で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の **GitHub Actions Workflows** の指針も確認してください。
3. `.github/instructions` フォルダーを開き、Astro ファイル、Drizzle データレイヤー、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが repo root 相対の glob を指定しています。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルが対象です。
5. このプロジェクトの単体テストに特化した指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで読みます。ほかの指示ファイルや既存ファイルへのリンクを確認します。パスは repo root ではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次に TSDoc とファイルコメントヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

この演習で行う編集は、コード内の TSDoc とファイルレベルのコメントヘッダーを求めるプロジェクト全体のルールを追加することです。後の演習で Issue を割り当てるとき、cloud agent はこの指示を読み込みます。

ブランチを作成します。次の演習で Issue を割り当てると、cloud agent は対象 Issue のブランチから作業します。指示を `main` に取り込む必要がありますが、ここでは変更をきれいに管理するためにブランチを使います。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` にプロジェクト標準を記載し、コード提案を改善します。

1. `.github/copilot-instructions.md` を開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近です。コーディング標準は記載されていますが、コード内ドキュメントのルールはありません。
3. 既存の標準の直後に、ファイルコメントヘッダーと TSDoc doc comment を追加するよう、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリレベル (`.github/copilot-instructions.md`) のファイルには全体に適用する指針を、`*.instructions.md` には特定の言語、ファイル種別、タスク向けの指示を記載できます。今回のようなプロジェクト全体の標準はリポジトリレベルのファイルに追加します。

## 指示の更新を commit、push、マージする

Cloud agent は Issue が対象とするブランチから指示ファイルを読み込みます。次の演習で `main` からブランチを作って作業するため、更新した指示を `main` に取り込んでおきます。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. GitHub.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で cloud agent はこれらの指示を読み込みます。

> [!TIP]
> ワークショップで `main` に直接作業する場合は、ブランチを省略して `main` に commit してもかまいません。ブランチを作成する手順は、実際のプロジェクトでの流れを再現しています。

## まとめと次のステップ

このプロジェクトの指示ファイルから Copilot がコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。このハーネスの後半で cloud agent が作成するプルリクエストに、その標準が反映されます。

次は[最初の Issue を Copilot cloud agent に割り当て][next-lesson]ます。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot の指示をよりよく書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

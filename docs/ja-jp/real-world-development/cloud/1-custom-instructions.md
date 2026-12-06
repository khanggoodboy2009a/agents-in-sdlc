---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合、その情報にアクセスできるようにします。[命令ファイル][instruction-files]を使ってガイダンスを伝えると、Copilot が何をするかだけでなく、どのように実行するかも理解できるようになります。

この演習では、次の内容を学習します。

- リポジトリのカスタム命令とパス別の命令ファイルによって、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメントの標準が Copilot に伝わる方法を確認する。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用する新しい標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更前と変更後のプロンプトを比較しません。Copilot cloud agent は GitHub issue を使って非同期に作業するため、リアルタイムで影響を並べて示すのが難しいためです。このハーネスの後半で cloud agent が作成したプルリクエストをレビューするときに、命令ファイルの影響を確認できます。

## 命令ファイル

### シナリオ

優れた開発チームである Tailspin Toys では、開発プラクティスに関するガイドラインと要件を定めています。

- データレイヤーには、常にユニットテストが必要です。
- UI はダークモードにし、現代的な見た目にします。
- TSDoc のドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

命令ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行できるようにします。

### カスタム命令

カスタム命令を使うと、コンテキストや希望する方法を Copilot に伝え、コーディングスタイルや要件を理解しやすくできます。コーディング規約、ライブラリ、コードに含めるコメントの種類などを指定でき、より適切な提案やコードスニペットを得るのに役立ちます。リポジトリ全体に適用する命令ファイルや、特定の種類のファイルに適用する命令ファイルを作成できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリでの**すべての**リクエストに Copilot が使用する単一の命令ファイルです。Copilot に送るチャットや CLI のほとんどのリクエストに関係する、プロジェクトレベルのコンテキストを記載します。使用する技術スタック、開発内容の概要、ベストプラクティス、全体に適用するガイダンスなどが含まれます。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイルの種類に合わせて作成できます。TypeScript や Astro などの特定の言語や、UI コンポーネントまたはユニットテスト一式の作成などのタスクについて、ガイドラインを記載できます。

> [!NOTE]
> IDE で作業する場合、命令ファイルは Copilot Chat のコード生成にのみ使われます。コード補完や次の編集候補には適用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの命令と、`applyTo` フロントマターが設定された `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は、AGENTS.md や CLAUDE.md など、[ほかの標準に基づく命令ファイル][custom-instructions-support]もサポートしています。

### 命令ファイルを管理するためのベストプラクティス

命令ファイルの作成について詳しく説明することは、このワークショップの範囲外です。サンプルプロジェクトに含まれる例は、一般的な方法を示しています。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、構築中の内容、プロジェクトの構造、全体に適用するコーディング標準など、プロジェクトレベルのガイダンスを記載します。
- `*.instructions.md` ファイルには、ユニットテスト、Astro コンポーネント、データレイヤーなどのファイルの種類や、特定のタスクに関する命令を記載します。
- 自然な言葉で、明確なガイダンスと、コードのよい例・避けるべき例を示します。

命令ファイルを作成する唯一の正解や、AI を使う唯一の方法はありません。プロジェクトに合った方法を試しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分に整備された命令ファイルを用意してください。このプロジェクトに含まれる命令を確認すると、[UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルが見つかります。
>
> Copilot に命令ファイルを作成してもらうこともできます。操作方法は利用する環境によって異なります (たとえば VS Code の **チャットの構成 → エージェントの命令を生成**、Copilot CLI の `/init` など)。現在の環境に関係する場合は、各レッスンで説明します。
>
> テンプレートや出発点を探している場合は、命令ファイルやカスタムエージェントなどが含まれる [awesome-copilot][awesome-copilot] リポジトリを確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリに用意されている命令ファイルを読んでください。全体に適用する `copilot-instructions.md` が 1 つと、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** のガイダンスがあります。ここに記載された内容は、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどに関する命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フロントマターが、適用対象を指定する glob です。ここでは、たとえば `**/*.test.ts` に一致する TypeScript のテストファイルに適用されます。
5. このプロジェクトでユニットテストを作成するときの命令を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開いて末尾まで読みます。`unit-tests.instructions.md` などの命令ファイルや既存のプロジェクトファイルへのリンクを確認します。これにより、命令を小さく再利用可能なファイルに分け、Copilot がコードを作成するときに参考にする例を示せます。ここに記載されたパスはリポジトリのルートではなく、命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc のドキュメントコメントとファイルヘッダーコメントのルールを追加します。

## リポジトリ全体に適用する標準を追加する

この演習で編集するのは、プロジェクト全体に適用するルールの追加だけです。コード内の TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーを必須にします。後の演習で issue を割り当てるとき、cloud agent はこの命令を参照します。

編集の前に、作業用ブランチを作成します。cloud agent は issue の対象ブランチにある命令を読み込みますが、この演習では変更をきれいにコミットします。

1. Codespace のターミナルで、次のコマンドを実行してブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前に説明したように、`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を提供するファイルです。コードの提案を改善するために、リポジトリのコーディング標準が記載されていることを確認します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目あたりにあります。プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関するルールはありません。そのため、生成されたヘルパー関数にドキュメントコメントが含まれていませんでした。
3. 既存の標準のすぐ下に次の Markdown を追加し、ファイルヘッダーと TSDoc のドキュメントコメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、全体的なガイダンスはリポジトリレベルの `.github/copilot-instructions.md` に記載できます。特定の言語、ファイルの種類、タスクに関する命令は `*.instructions.md` ファイルに記載できます。今回追加したドキュメントコメントのルールなど、プロジェクト全体の標準にはリポジトリレベルのファイルが適しています。

## 命令の変更をコミット、プッシュ、マージする

cloud agent は、issue が対象とするブランチにある命令ファイルを読み込みます。次の演習で issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。cloud agent が命令を読み込めるように、変更を `main` にマージする必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で割り当てる issue に取り組むとき、cloud agent はこの命令を読み込みます。

> [!TIP]
> このワークショップで `main` ブランチに直接作業する場合は、ブランチを作る手順を飛ばして `main` に直接コミットしてもかまいません。ブランチを使うのは、実際のプロジェクトで行う方法に合わせるためです。

## まとめと次のステップ

Copilot がこのプロジェクトの命令ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。このハーネスの後半で、cloud agent が作成するプルリクエストを確認すると、追加した標準が反映されていることが分かります。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [効果的なカスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

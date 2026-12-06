---
title: "演習 1 - カスタム命令 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合、その情報にアクセスできるようにします。Copilot に特定のコンテキストを伝える方法はいくつかあります。その中でも重要なのが、コード生成のガイダンスを伝える[命令ファイル][instruction-files]です。

この演習では、次の内容を学習します。

- リポジトリのカスタム命令とパス別の命令ファイルによって、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメントの標準が Copilot に伝わる方法を確認する。
- 現在の命令を使って、フィルター機能用の最初のデータスライス (発行元ヘルパー) を生成する。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用する新しい標準を追加する。
- 同じプロンプトを再実行し、生成されるコードに新しい標準が反映されることを確認する。
- 命令の更新とフィルター機能の一部を `main` にコミットし、次の演習で Copilot が更新したガイダンスを利用できるようにする。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot は非決定的に動作します。この演習では、出力を一字一句一致させるのではなく、命令の更新後に動作がどのように変化するかを確認します。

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
> GitHub Copilot を使うプロジェクトには、十分に整備された命令ファイルを用意してください。このプロジェクトの命令を確認すると、[UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルが見つかります。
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
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象を指定する glob です。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルに適用されます。
5. このプロジェクトでユニットテストを作成するときの命令を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開いて末尾まで読みます。`unit-tests.instructions.md` などの命令ファイルや既存のプロジェクトファイルへのリンクを確認します。これにより、命令を小さく再利用可能なファイルに分け、Copilot がコードを作成するときに参考にする例を示せます。ここに記載されたパスはリポジトリのルートではなく、命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc のドキュメントコメントとファイルヘッダーコメントのルールを追加します。

## 変更用ブランチを作成する

ベストプラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使用した Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 次のコマンドを実行してブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 命令を更新する**前**に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

カスタム命令の効果を確認するには、まず現在の命令ファイルが適用された状態でプロンプトを送信します。その後、命令を更新して、同じプロンプトを再送信したときに違いを確認します。

1. Copilot が必要なコンテキストだけを取得するよう、前の演習で開いたエディタータブを閉じます。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に示します。
3. Chat ビューのエージェント選択メニューから **Agent** を選び、Copilot がファイルを変更できるようにします。

   ![Chat ビューでエージェントを選択する画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べてコードを変更します。多くの場合、ヘルパーファイルとテストの両方が対象になります。
6. 提案されたヘルパーが、最初の引数に `db` クライアントを受け取る型付き関数で、発行元の型付き配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に基づいています。
7. 提案されたコードには、TSDoc のドキュメントコメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示しなくてもドキュメントコメントを追加する場合があります。その場合でも問題ありません。命令を更新した後に動作の一貫性が改善されることを確認するのが、この演習の目的です。

## リポジトリ全体に適用する標準を追加する

前に説明したように、`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を提供するファイルです。コードの提案を改善するために、リポジトリのコーディング標準を追加します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目あたりにあります。プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関するルールはありません。そのため、生成されたヘルパーにドキュメントコメントが含まれていませんでした。
3. 既存の標準のすぐ下に次の Markdown を追加し、ファイルヘッダーと TSDoc のドキュメントコメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、全体的なガイダンスはリポジトリレベルの `.github/copilot-instructions.md` に記載できます。特定の言語、ファイルの種類、タスクに関する命令は `*.instructions.md` ファイルに記載できます。今回追加したドキュメントコメントのルールなど、プロジェクト全体の標準にはリポジトリレベルのファイルが適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話をクリアします。
2. `src/lib/publishers.ts` をもう一度開き、Copilot が適切なファイルに注目するようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されていることを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディングプラットフォームの発行元データアクセスヘルパーです。
    * データベースから発行元情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * すべての発行元を ID と名前とともに返します。
    *
    * @param db - Drizzle データベースクライアント。
    * @returns 発行元オブジェクトの配列に解決される Promise。
    */
   ```

Copilot に新しいプロジェクト標準を伝え、次の演習で使う実際のコードに適用できました。

## 命令をコミットしてブランチをプッシュする

命令ファイルもリポジトリの他のファイルと同じように、ソース管理で管理します。変更をコミットし、ブランチをリポジトリにプッシュします。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルウィンドウを開きます。
2. ターミナルで次のコマンドを実行し、命令の更新とヘルパーの変更が存在することを確認します。

   ```bash
   git status
   ```

3. ターミナルで、命令の更新とヘルパーの基盤に関する Copilot の変更をすべてステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の関連変更 (テストなど) が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルからブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の issue に関連付けてプルリクエストを作成します。手動で行う代わりに、プロジェクトに接続済みの GitHub ツールを Copilot に使ってもらいます。issue を探し、issue をクローズする PR を作成してからマージするよう依頼します。

> [!NOTE]
> この演習では、Copilot が初めて GitHub 上で操作します。プロジェクトテンプレートには GitHub ツールがすでにワークスペースに接続されているため、追加のセットアップは不要です。Copilot が初めてツールを使うとき、VS Code で GitHub へのサインインを求められる場合があります。指示に従って許可してください。後の演習で、この接続の仕組みである Model Context Protocol (MCP) を学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択で **Agent** が選択されていることを確認します。
3. 命令ファイルの更新に関する issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。命令の更新と、新しい発行元ヘルパーの基盤の両方を説明に含めます。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探し、PR を作成します。
5. Copilot が GitHub 操作を実行してよいか **Allow** を求めたら、コマンドを確認して適切に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトを使って PR をマージし、ブランチを `main` に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot が GitHub 操作やシェルコマンドを実行してよいか **Allow** を求めたら、コマンドを確認して適切に **Allow** を選択します。

GitHub Copilot の支援でプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilot がこのプロジェクトの命令ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- 既存の命令を適用した状態でコード生成のプロンプトを送り、Copilot が生成する内容を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。
- 同じプロンプトを再実行し、提案されたコードに新しい標準が反映されることを確認しました。
- 命令の更新とヘルパーの基盤を `main` にコミットし、次の演習で利用できるようにしました。

次は、Copilot がコードベース全体に新機能を追加するときに[agent mode][next-lesson]で命令を活用します。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [効果的なカスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム命令][personal-instructions]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

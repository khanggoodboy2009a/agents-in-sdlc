---
title: "レッスン 4 - カスタム命令で Copilot を導く"
description: "リポジトリの命令を確認し、ドキュメントの標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合、そのガイダンスを Copilot が参照できるようにします。[命令ファイル][instruction-files]には、作成するコードの内容だけでなく、コードの構成方法も記述できます。フィルター機能を構築したので、Copilot が参照した命令を確認し、ドキュメントの標準を追加して、コードに適用します。

このレッスンでは、次の内容を学習します。

- リポジトリの命令やパス別の命令がエージェントに適用される仕組みを確認する。
- コーディング標準を守るために命令ファイルを更新する。
- 命令ファイルがコードに与える影響を確認する。

## シナリオ

Tailspin Toys では、開発プラクティスに関するガイドラインと要件を定めています。

- コメントには、コードの言い換えではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` にあるエクスポート関数には、その目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記述します。該当する場合は、注入可能な `db` 引数についても記述します。
- 再利用可能な Astro コンポーネントには `Props` の契約を記述します。関連コードが変更されたときは、コメントも最新の状態に保ちます。
- 既存のフォーマットと lint のガイダンスを維持します。

命令ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行できるようにします。

## 命令ファイル

カスタム命令を使うと、コンテキストや希望する方法を Copilot に伝え、コーディングスタイルや要件を理解しやすくできます。コーディング規約、ライブラリ、コメントの書き方などを指定できるため、より適切な提案やコードスニペットを得るのに役立ちます。リポジトリ全体に適用する命令ファイルや、特定のファイルに適用する命令ファイルを作成できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリでの**すべての**リクエストに Copilot が使用する単一の命令ファイルです。ほとんどのリクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル形式、タスクに関するガイドラインを記載します。

> [!NOTE]
> その他の命令形式やサポート状況は、環境によって異なります。特定の形式を前提にする前に、[カスタム命令のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム命令ファイルを確認する

このスタータープロジェクトには、すでに命令ファイルが含まれています。変更を加える前に、既存の内容と変更後の影響を確認します。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングに関するガイダンスを確認します。この命令は、リポジトリで Copilot とやり取りするすべての場面に適用されます。
4. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどに関する命令があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、命令を適用するファイルを指定する glob であることを確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、他の命令ファイルや既存のプロジェクトファイルへのリンクを確認します。命令を小さく再利用可能なファイルに分け、Copilot が従う例を示せます。

## チームのガイダンスに合わせて命令ファイルを更新する

既存のファイルはよい出発点ですが、追加したい内容があります。新しい TypeScript に TSDoc コメントを記述するよう、中心となる `copilot-instructions.md` を変更します。

1. `.github/copilot-instructions.md` で **Code formatting guidance** というセクションを探します。35 行目あたりにあります。
2. セクションの最後に、次の項目を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は、会話の開始時にリポジトリの命令を読み込みます。更新した命令を反映するには、フィルター機能のコンテキストを保持したまま会話を終了して再開します。

1. フィルター機能の会話がまだ開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートで `game-filters-cli` ブランチをチェックアウトした状態で、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   メッセージが表示された場合は、フィルター機能の会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスを適用するよう、Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、その説明がコードに正確に対応していることを確認します。

## まとめと次のステップ

Copilot CLI がコンテキストを参照する方法を確認し、新しい標準を機能に適用しました。具体的には、次の作業を行いました。

- リポジトリの命令とパス別の命令ファイルがエージェントに適用される仕組みを確認しました。
- 命令ファイルを更新して、コーディング標準を守るようにしました。
- 命令ファイルがコードに与える影響を確認しました。

次は、再利用可能な `quality-checks` スキルを[カスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI にカスタム命令を追加する][instruction-files]
- [カスタム命令のサポート][custom-instructions-support]
- [効果的なカスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

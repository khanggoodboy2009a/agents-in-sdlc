---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの 2 つの演習では、ユーザーエクスペリエンスの改善と機能追加を目的とする 3 つの個別タスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業するよう設計されていますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。[GitHub.com のエージェントページ][agents-page]もその 1 つです。このミッションコントロールでは、開いているプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。実行された操作を調べたり、進行中のセッションに方向を示したりできます。

このレッスンでは、次の内容を学習します。

- エージェントページを開き、cloud agent のタスクを監視する。
- 進行中のセッションに追加の機能を依頼する。

## シナリオ

ハイコントラストモードの作成をエージェントに割り当てた後、チームはライトモードも追加するよい機会だと考えました。サイトのスタイル更新と切り替え機能の追加にすでに取り組んでいるため、ライトモードも含めるのが適切です。エージェントに方向を示し、ハイコントラストだけでなくライトモードも追加してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状況を確認します。

1. [Copilot エージェントページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインの両方に表示されるタスクの一覧を確認します。Copilot に割り当てた次のタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトにハイコントラストモードを追加する。
3. 実行中のタスクを 1 つ選択し、Copilot が行った操作を確認します。次のような操作が含まれます。
   - リポジトリからコードをチェックアウトする。
   - Copilot が作業する環境を作成する。
   - MCP サーバーをセットアップする。
   - 割り当てられたタスクを完了するためのさまざまな手順を実行する。

> [!NOTE]
> 表示される正確な手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを表示し、さらに詳しく監視できます。

## cloud agent に方向を示す

現在実行中のタスクを確認できました。次に、Copilot がハイコントラストモードに取り組んでいる間に、ライトモードの切り替えも追加するよう依頼します。

1. ハイコントラストモードを追加しているセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

   ![ミッションコントロールでのアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すまで数分間セッションを確認します。次の例に似たメッセージが表示されたら、作業が始まっています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを追加します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![cloud agent タスクの画面。エージェントページで「Steer active session while Copilot is working」ダイアログが強調表示されています。](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業の流れに追加したことを確認します。

## Copilot に作業を任せる

前回と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中だった手順が終わると、新しい依頼が作業の流れに反映されます。

これまでと同様に、完了まで数分かかります。少し休憩して、ここまでに学習した内容を振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視し、方向を示す中心的な場所である Copilot エージェントページを確認しました。このミッションコントロールを使うと、進行中または完了したタスクを追跡し、実行中の作業をレビューし、作業中のタスクに追加のガイダンスを伝えたり、範囲を調整したりできます。

次の内容を学習しました。

- ミッションコントロールとエージェントページを使って cloud agent のタスクを監視しました。
- 進行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能の作業を完了する間に、Copilot が作成したプルリクエストを[反復して改善する][next-lesson]方法を確認しましょう。

## リソース

- [Copilot エージェントページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

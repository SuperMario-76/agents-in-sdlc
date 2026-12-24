---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー体験の改善と機能追加を目的とする 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。たとえば、GitHub.com の[エージェントページ][agents-page]では、オープンなプルリクエストがあるすべてのエージェントタスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次の操作を行います。

- エージェントページで cloud agent のタスクを監視します。
- 実行中のセッションに指示を送り、追加機能を依頼します。

## シナリオ

エージェントに高コントラストモードの作成を依頼した後、チームはライトモードも追加したいと考えました。サイトのスタイルを更新し、切り替え機能を追加する作業をすでに行っているため、ライトモードも含めるのが自然だと思われます。エージェントの作業を誘導し、高コントラストとライトモードの両方を追加してもらいましょう。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メインペインと左側のペインにあるタスクの一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲームを変更するための API を生成する。
   - Web サイトに高コントラストモードを追加する。
3. 実行中のタスクを選択し、Copilot が実行したタスクを確認します。次のような操作が含まれます。
   - リポジトリをチェックアウトする。
   - Copilot が作業する環境を作成する。
   - MCP サーバーをセットアップする。
   - 割り当てられたタスクを完了するための各種手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認してください。PR と変更されたファイルを確認し、作業をさらに詳しく監視できます。

## cloud agent に指示を送る

実行中のタスクを確認できたので、高コントラストモードに取り組んでいる Copilot に、ライトモードの切り替え機能も追加するよう依頼します。

1. 高コントラストモードを追加しているセッションを選択します。正確なタイトルは、Copilot が使った名前と作業状況によって異なります。

    ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セッションがセットアップを完了して作業を始めるまで、数分間確認します。次のようなメッセージが表示されたら作業開始です。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェントページで、Steer active session while copilot is working ダイアログが強調表示された cloud agent タスクの画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に取り込む様子を確認します。

## Copilot の作業を待つ

前回と同じように、Copilot が更新されたタスクに取りかかります。メッセージを送信した時点で作業中だった手順を終えた後、新しい依頼が作業に反映されます。

今回も完了まで数分かかります。待っている間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視・誘導するための中心的な場所である Copilot agents ページを紹介しました。ここでは、進行中または完了したすべてのタスクを追跡し、実行中の作業を確認したり、進行中のタスクを変更するための指示を送ったりできます。

次のことを学びました。

- Mission control とエージェントページで cloud agent のタスクを監視する。
- 実行中のセッションに指示を送り、追加機能を依頼する。

Copilot がアクセシビリティ機能の作業を続けている間に、Copilot が作成したプルリクエストを[反復的に改善する][next-lesson]方法を確認しましょう。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復的に改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

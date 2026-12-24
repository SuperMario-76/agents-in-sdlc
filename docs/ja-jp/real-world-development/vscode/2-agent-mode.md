---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションに小さな更新を加えるだけでも、通常は複数のファイルを変更し、テストを実行するなど、さまざまな作業が必要です。開発者は必要なファイルを探し、変更を行い、テストを実行し、デバッグし、変更漏れのファイルを特定して、さらに更新するという作業を繰り返します。

Copilot Agent Mode は、こうした作業を支援します。

Copilot Agent Mode は IDE でより自律的に作業します。開発者と同じように既存のプロジェクト構造を調べ、必要な変更を行い、テストなどのタスクを実行し、見つかった問題を自動的に修正します。Agent Mode を使って、サイトに新しい機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる体験を提供します。agent mode は IDE 内でタスクを実行するため、すばやいフィードバックと対話が可能です。cloud agent はチームメンバーのように非同期で作業し、issue とプルリクエストを通じてやり取りするよう設計されています。

この演習では、次の方法を学びます。

- Copilot Agent Mode でプロジェクトを調べ、関連ファイルを特定し、複数の変更を連携して行う。
- GitHub Copilot Agent Mode で UI とデータレイヤーにまたがる新機能を実装する。
- Copilot Agent Mode が生成した変更とテストをレビューしてから、コードベースにマージする。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリとパブリッシャーで絞り込めるようにしたいと考えています。前の演習ではパブリッシャー ヘルパーを追加しました。次に Copilot Agent Mode を使い、残りのデータレイヤー、UI、テストの作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを見て、現在の機能を確認します。

この Web サイトは、開発者向けテーマのボードゲーム用クラウドファンディングプラットフォームです。ゲームの一覧と詳細を表示します。Astro アプリケーションは、ビルド時にページを静的 HTML として生成します。ページはフロントマター内で Drizzle ORM を使ってローカル SQLite データベースを直接クエリします。別のバックエンド API やクライアントサイド UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に置き、インタラクティブな機能は標準 DOM API を使う小規模な Astro `<script>` で追加します。

### Web サイトを起動する

Web サイトを簡単に実行できるように、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. Codespace に戻ります。前の演習の後、`main` に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、Codespace 内に新しいターミナルウィンドウを開きます。
3. フィルタリング作業用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL を示すメッセージが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう促すダイアログが表示された場合は、**x** を選択して閉じてください。

5. ターミナルで Astro サーバーのアドレス `http://localhost:4321` を選択するとき、Mac では <kbd>Command</kbd> キー、Windows/Linux では <kbd>Ctrl</kbd> キーを押したままにします。

> [!NOTE]
> Codespace のターミナルで localhost URL のリンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的に転送されます。これは、Web サーバーを実行している Codespace へのプライベートなトンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。主な機能は次のとおりです。

- **ホームページ**: ボードゲームのタイトル、画像、説明を一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなど、詳細情報を表示します。

## Copilot とバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。該当する手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加して改善しましょう。まずバックログを確認します。テンプレートからプロジェクトを作成したときに issue のバックログも自動作成されています。GitHub Copilot に内容を表示するよう依頼します。

1. Chat ビューのエージェント選択メニューから **Agent** を選択します。**Agent** は、ファイル間の変更を自律的に計画・実装し、ターミナルコマンドやツールを実行できます。

   ![Chat ビューの agent picker の画面。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨するものではありません。このワークショップの作成時には Claude Sonnet 4.5 を使用したため、比較的一貫した体験を得られるよう手順に含めています。ただし、LLM の動作は確定的ではなく、ワークショップに記載されたものと異なる提案が表示される場合があります。これは正常な動作です。

> [!NOTE]
> LLM の動作は確定的ではないため、Copilot が別の MCP コマンドを使用する場合がありますが、タスクは同様に完了できるはずです。

3. 次のプロンプトを Copilot に送信し、issue のバックログについて尋ねます。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot がユーザーに最も役立つと考える順に、項目の優先順位も付けています。

## 指示ファイルを確認する

Copilot にコードを生成させる前に、作業のコンテキストを伝える指示ファイルを確認しましょう。Web サイトに機能を追加する方法が記載されている [ユーザーインターフェイス (UI) 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加に関する全般的なガイダンスを確認します。たとえば、次の内容があります。
   - アーキテクチャの概要。
   - コンポーネントの設計、テスト可能性、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle など、ファイル種別ごとの指示ファイルへのリンク。

> [!TIP]
> 指示ファイルから、他の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所からの相対パスです。指示を再利用しやすくし、複雑な内容を小さなファイルに分け、例やテンプレートを示すのに役立ちます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも次の 3 つの更新が必要です。

- データレイヤー (`src/lib/`) に残りのフィルタリングロジックを追加または調整する。
- フィルタリングの動作を確認するテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

さらに、コードベースにマージする前にテストを実行し、成功させる必要があります。Copilot Agent Mode にこれらの作業を任せてみましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択して、指示ファイルを追加します。

   ![UI 指示ファイルを選択する例を示す画面](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント選択メニューで、引き続き **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker の画面。](../../../_images/shared-chat-mode-selector.png)

4. モデルが引き続き **Claude Sonnet 4.5** であることを確認します。
5. バックログの関連 issue に基づいて機能を実装するよう、次のプロンプトで Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを探す様子を確認します。データレイヤーのヘルパー、UI、テストを見つけて、ファイルの変更とテストの実行を始めます。

   ![Copilot がプロジェクトファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、変更、テストの実行など、複数のタスクを行います。タスクやコードベースの複雑さによっては、数分かかる場合があります。作業中、コードエディターに **Keep** と **Undo** が表示されることがあります。Copilot の完了後、すべての変更に対して **Keep** または **Undo** を選べるので、作業中に選択する必要はありません。

7. Copilot に求められたら **Continue** を選択し、テストを実行します。

   ![テストを実行してよいか確認する Copilot Chat ペインのダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりする場合があります。問題ありません。Copilot はタスクを完了してエラーを検出しなくなるまで、コード生成とテストを繰り返します。

   ![Copilot Agent Mode との完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

お疲れさまでした。この演習では、GitHub Copilot Agent Mode を使って Tailspin Toys の Web サイトに新しい機能を追加する方法を学びました。

- GitHub Copilot Agent Mode で UI とデータレイヤーにまたがる新機能を実装しました。
- Copilot Agent Mode でプロジェクトを調べ、関連ファイルを特定し、複数の変更を連携して行いました。
- Copilot Agent Mode が生成した変更とテストをレビューしてから、コードベースにマージする方法を確認しました。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### ボーナス演習 — ページングを実装する

ゲーム一覧が増えてくると、ページングが必要になります。この演習で学んだことを使い、Copilot にページングを追加するよう依頼してみましょう。次の点を検討してください。

- 既存の指示ファイルを使うなど、ベストプラクティスに従います。
- ページサイズをユーザーが選べるようにするか、固定にするかなど、ページングの方式を検討します。
- 希望どおりの実装に必要なガイダンスをプロンプトに含めます。
- Copilot にコンテキストを提供して変更を依頼し、反復が必要な場合があります。Copilot を使うときの通常の作業方法です。

## リソース

- [Copilot の ask、edit、agent mode: 機能と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

---
url: /ja/mod/claw.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span>

AI（Claude、Kimi、Codex など）を WeChat、企业微信、Feishu、Telegram に接続します。

グループチャットでボットをメンションすると、AI が自主的に資料を調べ、コードを書き、データを処理して結果を返します。

単に x claw と入力すれば AI 管理者と対話でき、プラットフォーム管理、チャット履歴の確認、定期タスクの設定ができます。


::: tip x claw と入力すると AI 管理者と対話でき、IM プラットフォームの管理、チャット履歴の確認、定期タスクの設定ができます。
x claw start でバックグラウンドサービスを開始し、x claw connect &lt;im&gt; で特定のプラットフォームに接続します。

x claw 'msg' は対話モードに入らずに単発でクエリや一次性タスクを実行できます。
:::


## 使用例

例: AI 管理者と対話する

```sh
x claw
```

例: claw のバックグラウンドサービスを開始する

```sh
x claw start
```

例: サービス開始後に WeChat に接続する

```sh
x claw connect weixin
```

例: チャット履歴をさっと問い合わせて要約を取得する

```sh
x claw '今天飞书群有什么重要消息'
```

例: 議論を要約し、アクションアイテムを抽出する

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

例: サービスを開始し、Feishu のすべてのグループに接続する

```sh
x claw start && x claw connect feishu:groups
```

例: サービス、IM 接続、定期タスクの状態を確認する

```sh
x claw status
```

例: claw サービスのログを表示する

```sh
x claw log
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claw start](/ja/mod/claw/start.md) | x claw のバックグラウンドサービスを開始する |
| [x claw stop](/ja/mod/claw/stop.md) | x claw のバックグラウンドサービスを停止し、ボットがメッセージの受信と返信を停止します |
| [x claw restart](/ja/mod/claw/restart.md) | x claw のバックグラウンドサービスを再起動し、IM プラットフォームに再接続する |
| [x claw service](/ja/mod/claw/service.md) | x claw のバックグラウンドサービスを管理する |
| [x claw status](/ja/mod/claw/status.md) | ゲートウェイサービスの状態を表示する |
| [x claw log](/ja/mod/claw/log.md) | ゲートウェイサービスのログを表示する（タイムライン順） |
| [x claw connect](/ja/mod/claw/connect.md) | 指定した IM プラットフォームに接続し、メッセージ監視チャネルを有効にします。複数のプラットフォームを同時に接続できます。 |
| [x claw disconnect](/ja/mod/claw/disconnect.md) | 指定した IM プラットフォームとの接続を切断し、メッセージ監視を停止します。複数のプラットフォームを同時に切断できます。 |
| [x claw agentrequest](/ja/mod/claw/agentrequest.md) | AI エージェントにメッセージリクエストを送信し、指定したタスクを実行して該当の IM セッションに結果を返信します。 |
| [x claw weixin](/ja/mod/claw/weixin.md) | WeChat のメッセージ検索ツール |
| [x claw telegram](/ja/mod/claw/telegram.md) | Telegram のメッセージ検索ツール |
| [x claw feishu](/ja/mod/claw/feishu.md) | Feishu のメッセージ検索ツール |
| [x claw cron](/ja/mod/claw/cron.md) | 定期タスク管理（x cron のラッパー） |
| [x claw harness](/ja/mod/claw/harness.md) | claw が使用するデフォルトのエージェントハーネスを表示または切り替える（例: claude、codex、kimi-cli）。 |
| [x claw manager](/ja/mod/claw/manager.md) | x claw のデフォルトサブコマンド。コア管理者と対話して、IM プラットフォーム、チャット履歴、定期タスクを管理します。 |
| [x claw workspace](/ja/mod/claw/workspace.md) | ワークスペースのテンプレートを手動で確認・更新する |
| [x claw init](/ja/mod/claw/init.md) | claw に必要な AI エージェント設定を初期化します（内部で x agent init を実行） |
| [x claw qywx](/ja/mod/claw/qywx.md) | Qywx（企業微信）のメッセージ検索ツール |

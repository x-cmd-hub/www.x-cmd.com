---
url: /ja/mod/qywx.md
---
# x qywx

x qywx を使って WXwork のメッセージを送信・受信する。


::: tip Webhook ボット (x qywx bot)
用途: グループへの一方向通知、例えば CI/CD ビルド通知 (GitHub Actions)、サーバー監視アラート

設定: https://x-cmd.com/mod/qywx/cookbook-1
:::

::: tip インテリジェントボット (x qywx abot)
用途: WebSocket のバックグラウンドリスナサービスを通じてメッセージを送受信する

初回セットアップには bot_id と bot_secret が必要 (WXwork オープ/platform でのアプリケーション作成から取得)

設定コマンド: x qywx --cfg bot_id=&lt;id&gt; bot_secret=&lt;secret&gt;
:::

::: tip claw と連携してプライベート AI アシスタントにする:
1. bot_id と bot_secret を設定する
2. WXwork バックグラウンドリスナサービスを開始する: x qywx abot service start
3. x claw を起動して WXwork と連携する: x claw start --qywx
:::


## 使用例

対話モードで設定を初期化する

```sh
x qywx init
```

WXwork グループにテキストメッセージを送信する

```sh
x qywx send --text "x-cmd 新版本发布成功"
```

インテリジェントボットを使ってテキストメッセージを送信する

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

インテリジェントボットのリスナサービスを開始する

```sh
x qywx abot service start
```

リスナサービスを停止する

```sh
x qywx abot service stop
```

対話型 REPL モードを開始し、メッセージをコマンドとして実行して出力を返す

```sh
x qywx react --runner repl
```

## 使用方法

```sh
x qywx [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--cfg` |  | Qywx の設定管理 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--cur` | 現在のセッションのデフォルト値管理 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x qywx send](/ja/mod/qywx/send.md) | WXwork グループボットを使ってメッセージを送信する (`x qywx bot send` と同等) |
| [x qywx bot](/ja/mod/qywx/bot.md) | WXwork グループボットを使ってメッセージを送信する |
| [x qywx abot](/ja/mod/qywx/abot.md) | WXwork インテリジェントボットを使ってメッセージを送信し、リスナサービスを管理する |
| [x qywx react](/ja/mod/qywx/react.md) | WXwork のメッセージを待ち受け、指定モードに応じて自動返信する |
| [x qywx listen](/ja/mod/qywx/listen.md) | WebSocket のロングコネクションで WXwork のメッセージを待ち受ける |
| [x qywx init](/ja/mod/qywx/init.md) | 対話モードを使って設定を初期化する |

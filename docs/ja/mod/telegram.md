---
url: /ja/mod/telegram.md
---
# x telegram

`x telegram` で Telegram グループやチャンネルにメッセージを送信します。初めて使用する場合は、ボットのトークンの設定が必要です。


::: tip グループボット (x telegram bot)
用途: グループやチャンネルへの一方向通知 (CI/CD のビルド通知、サーバー監視アラートなど)

初回使用にはボットトークンの設定が必要です

設定コマンド: x telegram --cfg token=&lt;token&gt;

設定ガイド: https://core.telegram.org/bots#how-do-i-create-a-bot
:::

::: tip x claw をプライベート AI アシスタントとして連携する：
1. ボットトークンを設定する
2. Telegram ゲートウェイサービスを開始する：x telegram bot service start
3. Telegram 経由で x claw を起動する: x claw start --telegram
:::


## 使用例

対話モードで設定を初期化する

```sh
x telegram init
```

グループボットのトークンを設定する

```sh
x telegram --cfg token=<token>
```

テキストメッセージを Telegram グループに送信する

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

テキストメッセージを Telegram チャンネルに送信する

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

a.png の画像を Telegram グループに送信する

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

Telegram ゲートウェイサービスを開始する

```sh
x telegram bot service start
```

ゲートウェイサービスの状態を表示する

```sh
x telegram bot service status
```

ゲートウェイサービスのログを表示する

```sh
x telegram bot service log
```

ゲートウェイサービスを停止する

```sh
x telegram bot service stop
```

## 使用方法

```sh
x telegram [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--cfg` |  | Telegram の設定を管理する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--cur` | 現在のセッションのデフォルト値管理 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x telegram send](/ja/mod/telegram/send.md) | Telegram グループボットを使ってメッセージを送信する（`x telegram bot send` と同等） |
| [x telegram bot](/ja/mod/telegram/bot.md) | Telegram グループボットを使ってメッセージを送信する |
| [x telegram listen](/ja/mod/telegram/listen.md) | Telegram メッセージをロングポーリングする |
| [x telegram parse](/ja/mod/telegram/parse.md) | Telegram メッセージを解析し、メディアファイルを自動ダウンロードする |
| [x telegram init](/ja/mod/telegram/init.md) | 対話モードで設定を初期化する |
| [x telegram react](/ja/mod/telegram/react.md) | Telegram メッセージを待ち受け、指定モードに基づいて自動返信する |

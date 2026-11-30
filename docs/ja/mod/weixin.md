---
url: /ja/mod/weixin.md
---
# x weixin

x weixin を使って WeChat clawbot にメッセージを送信します。初めて使用する場合は QR コードでのログイン設定が必要です。


::: tip
- 対話環境では `x weixin login` で QR コードを使ってログインできます。認証情報はローカルに保存されます。
- `x weixin --cfg bot_token=<bot_token>` を実行してボットトークンを直接設定することもできます。
:::


## 使用例

QR コードで WeChat ボットにログイン

```sh
x weixin login
```

メッセージの監視を開始

```sh
x weixin listen poll
```

WeChat ボットにテキストメッセージを送信

```sh
x weixin send --text "Hello from WeChat bot"
```

WeChat ボットに画像を送信

```sh
x weixin send --image /path/to/image.jpg
```

WeChat ボットにファイルを送信

```sh
x weixin send --file /path/to/file.pdf
```

対話型 REPL モードを開始し、受信したメッセージをコマンドとして実行して出力を返します

```sh
x weixin react --runner repl
```

直近 10 件のメッセージレコードを解析（メディアのダウンロードと復号を含む）

```sh
x weixin parse 1:10
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x weixin bot](/ja/mod/weixin/bot.md) | WeChat ボットの機能 |
| [x weixin send](/ja/mod/weixin/send.md) | WeChat ボットにメッセージを送信（'x weixin bot send' の短縮形） |
| [x weixin login](/ja/mod/weixin/login.md) | QR コードで WeChat ボットにログイン |
| [x weixin listen](/ja/mod/weixin/listen.md) | WeChat メッセージをロングポーリングで取得 |
| [x weixin parse](/ja/mod/weixin/parse.md) | WeChat メッセージを解析し、メディアファイルを自動でダウンロード・復号 |
| [x weixin react](/ja/mod/weixin/react.md) | WeChat メッセージを監視し、指定モードに応じて自動で返信 |
| [x weixin --cur](/ja/mod/weixin/--cur.md) | 現在のセッションのデフォルト値の管理 |
| [x weixin --cfg](/ja/mod/weixin/--cfg.md) | WeChat の設定管理 |

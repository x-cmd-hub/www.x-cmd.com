---
url: /ja/mod/discord.md
---
# x discord

x discord で Discord グループにメッセージを送信します。初めて使う場合は webhook URL の設定が必要です。


::: tip Discord グループボットの webhook URL の取得手順: https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks
- 対話環境では `x discord init` で設定を初期化できます。設定はローカルに保存されます
- `x discord --cfg webhook=<webhook_url>` コマンドを実行して webhook URL を追加します
:::


## 使用例

テキストメッセージをあなたの discord に送信する

```sh
x discord send <content>
```

## 使用方法

```sh
x discord [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--cfg` |  | Discord の設定を管理する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--cur` | 現在のセッションのデフォルト値の管理 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x discord send](/ja/mod/discord/send.md) | メッセージを送信する |
| [x discord bot](/ja/mod/discord/bot.md) | メッセージを送信する |
| [x discord init](/ja/mod/discord/init.md) | 対話モードで設定を初期化する |

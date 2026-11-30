---
url: /ja/mod/dingtalk.md
---
# x dingtalk

x dingtalk を使用して Dingtalk グループにメッセージを送信します。初めて使用する場合は webhook url の設定が必要です。


::: tip Dingtalk グループボットの webhook url の取得手順: https://open.dingtalk.com/document/orgapp/custom-robot-access#title-jfe-yo9-jl2
- 対話環境では `x dingtalk init` を使って初期化設定を行えます。設定はローカルに保存されます。
- `x dingtalk --cfg webhook=<webhook_url>` を実行して webhook url を追加することもできます。
:::


## 使用例

webhook url を設定する

```sh
x dingtalk --cfg webhook=<webhook>
```

Dingtalk グループにテキストメッセージを送信する

```sh
x dingtalk send --text "x-cmd 新版本发布成功"
```

Dingtalk グループに markdown メッセージを送信する

```sh
x dingtalk send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

「Demo of Dingtalk」というタイトルのメッセージが送信され、"https://x-cmd.com/mod/dingtalk" へのリンクが含まれます

```sh
x dingtalk send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

## 使用方法

```sh
x dingtalk [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--cfg` |  | Dingtalk の設定を管理する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--cur` | 現在のセッションのデフォルト値の管理 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x dingtalk send](/ja/mod/dingtalk/send.md) | Dingtalk グループボットを使用してメッセージを送信する (`x dingtalk bot send` と同じ) |
| [x dingtalk bot](/ja/mod/dingtalk/bot.md) | Dingtalk グループボットを使用してメッセージを送信する |
| [x dingtalk init](/ja/mod/dingtalk/init.md) | 対話モードで設定を初期化する |

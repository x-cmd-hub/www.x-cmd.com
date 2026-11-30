---
url: /ja/mod/dingtalk/bot.md
---
# x dingtalk bot

Dingtalk グループボットを使用してメッセージを送信する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x dingtalk bot send](#x-dingtalk-bot-send) | Dingtalk グループボットを使用してメッセージを送信する |


### x dingtalk bot send

Dingtalk グループボットを使用してメッセージを送信する


- **使用例**:

Dingtalk グループにテキストメッセージを送信する

```sh
x dingtalk bot send --text "x-cmd 新版本发布成功"
```

Dingtalk グループに markdown メッセージを送信する

```sh
x dingtalk bot send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

「Demo of Dingtalk」というタイトルのメッセージが送信され、"https://x-cmd.com/mod/dingtalk" へのリンクが含まれます

```sh
x dingtalk bot send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

- **使用方法**:

```sh
x dingtalk bot send [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--raw` |  | 生の JSON を送信する |
| `--text` |  | テキストメッセージを送信する |
| `--markdown` |  | markdown メッセージを送信する |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--link` | リンクメッセージを送信する |
| `--richtext` | リッチテキストメッセージを送信する |
| `--sing_action` | 全体遷移の ActionCard メッセージを送信する |
| `--multi_action` | 独立遷移の ActionCard メッセージを送信する |

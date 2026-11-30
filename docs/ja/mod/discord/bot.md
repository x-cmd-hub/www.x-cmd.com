---
url: /ja/mod/discord/bot.md
---
# x discord bot

メッセージを送信する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x discord bot send](#x-discord-bot-send) | メッセージを送信する |


### x discord bot send

メッセージを送信する


- **使用例**:

テキストメッセージをあなたの discord に送信する

```sh
x discord bot send <content>
```

ローカルファイルをあなたの discord にアップロードする

```sh
x discord bot send file <file_path>
```

- **使用方法**:

```sh
x discord bot send [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--raw` |  |
| `--text` | テキストメッセージを送信する |
| `--file` | ローカルファイルをアップロードする |
| `--card` | カードタイプのメッセージを送信する |

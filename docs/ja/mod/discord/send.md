---
url: /ja/mod/discord/send.md
---
# x discord send

メッセージを送信する

## 使用例

テキストメッセージをあなたの discord に送信する

```sh
x discord send <content>
```

ローカルファイルをあなたの discord にアップロードする

```sh
x discord send file <file_path>
```

## 使用方法

```sh
x discord send [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--text` |  | テキストメッセージを送信する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--file` | ローカルファイルを送信する |
| `--card` | カードタイプのメッセージを送信する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x discord send --raw](#x-discord-send-raw) | 生の JSON を送信する |


### x discord send --raw

生の JSON を送信する


- **使用例**:

Markdown メッセージを Discord グループに送信する

```sh
x discord send --raw - <<A
  {
      "msgtype": "markdown",
      "markdown": {
          "content": ""
      }
  }
  A

```

ファイルから JSON データを読み取り、メッセージを送信する

```sh
cat markdown.json | x discord send --raw -
```

- **使用方法**:

```sh
x discord send --raw [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 送信される元の JSON メッセージの内容。"-" を使うと標準入力から JSON データを読み取れます |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json`, `-j` | JSON 形式で出力する |
| `--webhook` | メッセージを送信するために指定されたボットグループが使用する webhook |

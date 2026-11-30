---
url: /ja/mod/telegram/parse.md
---
# x telegram parse

Telegram メッセージを解析し、メディアファイルを自動ダウンロードする

## 使用例

チャット -967810017 の 1 行目から 10 行目までのメッセージレコードを解析する

```sh
x telegram parse -967810017 1:10
```

チャット -967810017 の 5 行目以降のメッセージレコードを解析する

```sh
x telegram parse -967810017 5
```

## 使用方法

```sh
x telegram parse <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | Telegram チャット ID またはチャンネル ID |
| `#2` | メッセージの行番号範囲（start:end または start 形式） |

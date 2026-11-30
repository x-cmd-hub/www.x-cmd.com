---
url: /ja/mod/feishu/parse.md
---
# x feishu parse

Feishu メッセージを解析し、メディアファイルを自動ダウンロードする

## 使用例

チャット oc_xxxxx の 1 行目から 10 行目までのメッセージ記録を解析する

```sh
x feishu bot parse oc_xxxxx 1:10
```

チャット oc_xxxxx の 5 行目からのメッセージ記録を解析する

```sh
x feishu bot parse oc_xxxxx 5
```

## 使用方法

```sh
x feishu parse <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | Feishu の Chat ID または会話 ID |
| `#2` | メッセージの行範囲。start:end または start の形式 |

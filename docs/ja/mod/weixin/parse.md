---
url: /ja/mod/weixin/parse.md
---
# x weixin parse

WeChat メッセージを解析し、メディアファイルを自動でダウンロード・復号

## 使用例

1 行目から 10 行目までのメッセージレコードを解析

```sh
x weixin parse 1:10
```

5 行目以降のメッセージレコードを解析

```sh
x weixin parse 5
```

## 使用方法

```sh
x weixin parse <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | メッセージの行番号範囲（start:end または start の形式） |

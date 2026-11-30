---
url: /ja/mod/tailer/sub.md
---
# x tailer sub

メッセージキューを購読する

## 使用例

例: mymq キューを購読する

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

例: mymq キューを一度きり購読する

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

## 使用方法

```sh
x tailer sub [FLAGS] <#1> <#2> <#3>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 購読ディレクトリのパス |
| `#2` | 購読者の名前 |
| `#3` | メッセージキューのフォルダパス |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--once` | 一度きりの購読、公開後に自動的に解除されます |

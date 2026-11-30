---
url: /ja/mod/tailer/unsub.md
---
# x tailer unsub

メッセージキューの購読を解除する

## 使用例

例: mymq の購読を解除する

```sh
x tailer unsub /tmp/subscriptions mymq
```

例: mymq の一度きり購読を解除する

```sh
x tailer unsub --once /tmp/subscriptions mymq
```

## 使用方法

```sh
x tailer unsub [FLAGS] <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 購読ディレクトリのパス |
| `#2` | 購読者の名前 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--once` | 一度きりの購読を解除する |

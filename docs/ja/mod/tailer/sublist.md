---
url: /ja/mod/tailer/sublist.md
---
# x tailer sublist

すべての購読者を一覧表示する

## 使用例

例: すべての購読者を一覧表示する

```sh
x tailer sublist /tmp/subscriptions
```

例: 一度きりの購読者のみを表示する

```sh
x tailer sublist --once /tmp/subscriptions
```

例: 常勤の購読者のみを表示する

```sh
x tailer sublist --always /tmp/subscriptions
```

## 使用方法

```sh
x tailer sublist [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 購読ディレクトリのパス |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--once` | 一度きりの購読者のみを表示する |
| `--always` | 常勤の購読者のみを表示する |

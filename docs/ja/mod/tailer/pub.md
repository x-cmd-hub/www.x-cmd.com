---
url: /ja/mod/tailer/pub.md
---
# x tailer pub

すべての購読者に向けてメッセージを配信する

## 使用例

例: すべての購読者に向けてメッセージを配信する

```sh
x tailer pub /tmp/subscriptions "hello world"
```

例: 一度きりの購読者に向けてのみ配信する

```sh
x tailer pub --once /tmp/subscriptions "hello world"
```

## 使用方法

```sh
x tailer pub [FLAGS] <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 購読ディレクトリのパス |
| `#2` | 配信するメッセージ（改行を含めることはできません） |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--once` | 一度きりの購読者に向けてのみ配信する |

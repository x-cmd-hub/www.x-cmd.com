---
url: /ja/mod/ssh.md
---
# x ssh

x-cmd ツールをリモートホストにデプロイする、強化された SSH 接続を提供します。

## 使用例

例: リモートホストに x-cmd ツールをデプロイする

```sh
x ssh setup user@hostname
```

## 使用方法

```sh
x ssh [SUB_COMMAND] <#1> <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | ホスト |
| `#n` | `ssh` のサブコマンドまたはオプションを拡張する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ssh setup](/ja/mod/ssh/setup.md) | リモートホストに x-cmd ツールをデプロイする |

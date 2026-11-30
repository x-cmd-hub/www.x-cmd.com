---
url: /ja/mod/keyring/cget_.md
---
# x keyring cget_

スクリプト向けの cget — iCloud Keychain から変数に読み込む。スクリプト内でバイト単位で往復させる場合に


::: tip
`cget` との違い: 標準出力ではなくシェル変数に書き込むため、`$()` 由来の末尾改行の問題がない。
:::


## 使用方法

```sh
x keyring cget_ [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | service 名 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(デフォルト x-cmd-keyring、Apple デバイスで共有) |

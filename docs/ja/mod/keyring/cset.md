---
url: /ja/mod/keyring/cset.md
---
# x keyring cset

iCloud Keychain に保存(検証: macOS のみ)。Apple デバイスと同期します


::: tip
システム設定で iCloud Keychain が有効になっている必要があります。Linux / Windows では `x keyring cset` は直ちに終了コード 64 で終了します。
:::


## 使用方法

```sh
x keyring cset [FLAGS] <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | service 名 |
| `#2` | password(省略すると stdin / tty プロンプトから読み取る) |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(デフォルト x-cmd-keyring、Apple デバイスで共有) |

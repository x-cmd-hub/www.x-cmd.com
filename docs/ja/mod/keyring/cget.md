---
url: /ja/mod/keyring/cget.md
---
# x keyring cget

iCloud Keychain から取得(検証: macOS のみ。`c` = cloud)。ログイン用 keychain をバイパスし、Apple デバイス間で同期します

## 使用方法

```sh
x keyring cget [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | service 名 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(デフォルト x-cmd-keyring、Apple デバイスで共有) |

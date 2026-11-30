---
url: /ja/mod/keyring/get.md
---
# x keyring get

keychain から保存済みのパスワードを取得する

## 使用例

namespace のデフォルトは x-cmd-&lt;UID&gt;; 他の namespace のエントリを読むには --ns を使う

```sh
x keyring get --ns alice github
```

## 使用方法

```sh
x keyring get [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | service 名 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(デフォルト x-cmd-&lt;UID&gt;) |

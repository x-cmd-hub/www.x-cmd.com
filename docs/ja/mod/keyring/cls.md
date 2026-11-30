---
url: /ja/mod/keyring/cls.md
---
# x keyring cls

iCloud Keychain の一覧(検証: macOS のみ)


::: tip
`security dump-keychain` の出力を解析します(既定の検索リストには iCloud が含まれます)。`ls` と同様に絞り込みます。既定では現在の namespace、`-a` で全部表示。
:::


## 使用方法

```sh
x keyring cls [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | service の任意フィルタ |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(デフォルト x-cmd-keyring、Apple デバイスで共有) |
| `-a`, `--all` | すべての namespace を列挙する |

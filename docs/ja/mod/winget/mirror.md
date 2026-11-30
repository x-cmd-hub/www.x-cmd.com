---
url: /ja/mod/winget/mirror.md
---
# x winget mirror

winget のミラーソースを管理する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x winget mirror set](#x-winget-mirror-set) | winget のミラーソースを設定する |
| [x winget mirror unset](#x-winget-mirror-unset) | ミラーソースの設定を解除する |
| [x winget mirror ls](#x-winget-mirror-ls) | winget で利用可能なすべてのミラーソースを一覧表示する |
| [x winget mirror current](#x-winget-mirror-current) | winget の現在のミラーソースを表示する |


### x winget mirror set

winget のミラーソースを設定する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x winget mirror set ustc](#x-winget-mirror-set-ustc) | USTC ミラーソースを設定します（"ustc" ソースを置き換えます） |


### x winget mirror set ustc

USTC ミラーソースを設定します（"ustc" ソースを置き換えます）


- **使用方法**:

```sh
x winget mirror set ustc
```

### x winget mirror unset

ミラーソースの設定を解除する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x winget mirror unset ustc](#x-winget-mirror-unset-ustc) | USTC ミラーソースをリセットする |
| [x winget mirror unset all](#x-winget-mirror-unset-all) | すべてのミラーソースを強制的にリセットする |


### x winget mirror unset ustc

USTC ミラーソースをリセットする


- **使用方法**:

```sh
x winget mirror unset ustc
```

### x winget mirror unset all

すべてのミラーソースを強制的にリセットする


- **使用方法**:

```sh
x winget mirror unset all
```

### x winget mirror ls

winget で利用可能なすべてのミラーソースを一覧表示する


- **使用方法**:

```sh
x winget mirror ls
```

### x winget mirror current

winget の現在のミラーソースを表示する


- **使用方法**:

```sh
x winget mirror current
```
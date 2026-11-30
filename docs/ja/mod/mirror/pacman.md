---
url: /ja/mod/mirror/pacman.md
---
# x mirror pacman

pacman 用の pacman ミラーを設定する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mirror pacman ls](#x-mirror-pacman-ls) | 利用可能なミラーソースを一覧表示する |
| [x mirror pacman current](#x-mirror-pacman-current) | 現在のミラーソースの URL を取得する |
| [x mirror pacman set](#x-mirror-pacman-set) | ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する |
| [x mirror pacman unset](#x-mirror-pacman-unset) | ミラー構成を復元しています |


### x mirror pacman ls

利用可能なミラーソースを一覧表示する


- **使用方法**:

```sh
x mirror pacman ls
```

### x mirror pacman current

現在のミラーソースの URL を取得する


- **使用方法**:

```sh
x mirror pacman current
```

### x mirror pacman set

ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する


- **使用方法**:

```sh
x mirror pacman set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソースの名前 |


### x mirror pacman unset

ミラー構成を復元しています


- **使用方法**:

```sh
x mirror pacman unset
```
---
url: /ja/mod/pacman/mirror.md
---
# x pacman mirror

pacman が現在使用しているミラーを表示または変更する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x pacman mirror ls](#x-pacman-mirror-ls) | 利用可能なミラーリストを表示します |
| [x pacman mirror current](#x-pacman-mirror-current) | 現在のミラーソースの URL を取得します |
| [x pacman mirror set](#x-pacman-mirror-set) | ミラーソースを設定します。現在のミラーソースから 1 つを選んで設定します |
| [x pacman mirror unset](#x-pacman-mirror-unset) | ミラー設定を復元する |


### x pacman mirror ls

利用可能なミラーリストを表示します


- **使用方法**:

```sh
x pacman mirror ls
```

### x pacman mirror current

現在のミラーソースの URL を取得します


- **使用方法**:

```sh
x pacman mirror current
```

### x pacman mirror set

ミラーソースを設定します。現在のミラーソースから 1 つを選んで設定します


- **使用方法**:

```sh
x pacman mirror set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソースの名前 |


### x pacman mirror unset

ミラー設定を復元する


- **使用方法**:

```sh
x pacman mirror unset
```
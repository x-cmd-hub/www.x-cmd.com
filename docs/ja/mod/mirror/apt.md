---
url: /ja/mod/mirror/apt.md
---
# x mirror apt

debian/ubuntu 用の apt ミラーを設定する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mirror apt ls](#x-mirror-apt-ls) | 利用可能なミラーソースを一覧表示する |
| [x mirror apt current](#x-mirror-apt-current) | 現在のミラーソースの URL を取得する |
| [x mirror apt set](#x-mirror-apt-set) | ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する |
| [x mirror apt unset](#x-mirror-apt-unset) | ミラー構成を復元しています |


### x mirror apt ls

利用可能なミラーソースを一覧表示する


- **使用方法**:

```sh
x mirror apt ls
```

### x mirror apt current

現在のミラーソースの URL を取得する


- **使用方法**:

```sh
x mirror apt current
```

### x mirror apt set

ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する


- **使用方法**:

```sh
x mirror apt set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソースの名前 |


### x mirror apt unset

ミラー構成を復元しています


- **使用方法**:

```sh
x mirror apt unset
```
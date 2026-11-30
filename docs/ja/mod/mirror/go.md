---
url: /ja/mod/mirror/go.md
---
# x mirror go

go のミラーを設定する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mirror go ls](#x-mirror-go-ls) | 利用可能なミラーソースを一覧表示する |
| [x mirror go current](#x-mirror-go-current) | 現在のミラーソースの URL を取得する |
| [x mirror go set](#x-mirror-go-set) | ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する |
| [x mirror go unset](#x-mirror-go-unset) | ソースを元の公式のものに戻す |


### x mirror go ls

利用可能なミラーソースを一覧表示する


- **使用方法**:

```sh
x mirror go ls
```

### x mirror go current

現在のミラーソースの URL を取得する


- **使用方法**:

```sh
x mirror go current
```

### x mirror go set

ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する


- **使用方法**:

```sh
x mirror go set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソースの名前 |


### x mirror go unset

ソースを元の公式のものに戻す


- **使用方法**:

```sh
x mirror go unset
```
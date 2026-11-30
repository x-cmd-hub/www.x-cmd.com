---
url: /ja/mod/mirror/pip.md
---
# x mirror pip

Python開発用の pip ミラーを設定する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mirror pip ls](#x-mirror-pip-ls) | 利用可能なミラーソースを一覧表示する |
| [x mirror pip set](#x-mirror-pip-set) | ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する |
| [x mirror pip current](#x-mirror-pip-current) | 現在のミラーソースの URL を取得する |
| [x mirror pip unset](#x-mirror-pip-unset) | ソースを元の公式のものに戻す |


### x mirror pip ls

利用可能なミラーソースを一覧表示する


- **使用方法**:

```sh
x mirror pip ls
```

### x mirror pip set

ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する


- **使用方法**:

```sh
x mirror pip set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソースの名前 |


### x mirror pip current

現在のミラーソースの URL を取得する


- **使用方法**:

```sh
x mirror pip current
```

### x mirror pip unset

ソースを元の公式のものに戻す


- **使用方法**:

```sh
x mirror pip unset
```
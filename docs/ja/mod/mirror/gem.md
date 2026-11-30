---
url: /ja/mod/mirror/gem.md
---
# x mirror gem

Ruby開発用の gem ミラーを設定する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mirror gem ls](#x-mirror-gem-ls) | 利用可能なミラーソースを一覧表示する |
| [x mirror gem current](#x-mirror-gem-current) | 現在のミラーソースの URL を取得する |
| [x mirror gem set](#x-mirror-gem-set) | ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する |
| [x mirror gem unset](#x-mirror-gem-unset) | ソースを元の公式のものに戻す |


### x mirror gem ls

利用可能なミラーソースを一覧表示する


- **使用方法**:

```sh
x mirror gem ls
```

### x mirror gem current

現在のミラーソースの URL を取得する


- **使用方法**:

```sh
x mirror gem current
```

### x mirror gem set

ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する


- **使用方法**:

```sh
x mirror gem set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソースの名前 |


### x mirror gem unset

ソースを元の公式のものに戻す


- **使用方法**:

```sh
x mirror gem unset
```
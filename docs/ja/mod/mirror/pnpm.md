---
url: /ja/mod/mirror/pnpm.md
---
# x mirror pnpm

Javascript/Typescript開発用の pnpm ミラーを設定する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mirror pnpm ls](#x-mirror-pnpm-ls) | 利用可能なミラーソースを一覧表示する |
| [x mirror pnpm set](#x-mirror-pnpm-set) | ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する |
| [x mirror pnpm current](#x-mirror-pnpm-current) | 現在のミラーソースの URL を取得する |
| [x mirror pnpm unset](#x-mirror-pnpm-unset) | ソースを元の公式のものに戻す |


### x mirror pnpm ls

利用可能なミラーソースを一覧表示する


- **使用方法**:

```sh
x mirror pnpm ls
```

### x mirror pnpm set

ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する


- **使用方法**:

```sh
x mirror pnpm set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソースの名前 |


### x mirror pnpm current

現在のミラーソースの URL を取得する


- **使用方法**:

```sh
x mirror pnpm current
```

### x mirror pnpm unset

ソースを元の公式のものに戻す


- **使用方法**:

```sh
x mirror pnpm unset
```
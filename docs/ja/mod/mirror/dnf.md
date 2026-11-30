---
url: /ja/mod/mirror/dnf.md
---
# x mirror dnf

dnf 用の dnf ミラーを設定する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mirror dnf ls](#x-mirror-dnf-ls) | 利用可能なミラーソースを一覧表示する |
| [x mirror dnf current](#x-mirror-dnf-current) | 現在のミラーソースの URL を取得する |
| [x mirror dnf set](#x-mirror-dnf-set) | ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する |
| [x mirror dnf unset](#x-mirror-dnf-unset) | ソースを元の公式のものに戻す |


### x mirror dnf ls

利用可能なミラーソースを一覧表示する


- **使用方法**:

```sh
x mirror dnf ls
```

### x mirror dnf current

現在のミラーソースの URL を取得する


- **使用方法**:

```sh
x mirror dnf current
```

### x mirror dnf set

ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する


- **使用方法**:

```sh
x mirror dnf set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソースの名前 |


### x mirror dnf unset

ソースを元の公式のものに戻す


- **使用方法**:

```sh
x mirror dnf unset
```
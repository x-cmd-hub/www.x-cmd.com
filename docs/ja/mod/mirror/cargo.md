---
url: /ja/mod/mirror/cargo.md
---
# x mirror cargo

Rust開発用の cargo ミラーを設定する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mirror cargo ls](#x-mirror-cargo-ls) | 利用可能なミラーソースを一覧表示する |
| [x mirror cargo current](#x-mirror-cargo-current) | 現在のミラーソースの URL を取得する |
| [x mirror cargo set](#x-mirror-cargo-set) | ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する |
| [x mirror cargo unset](#x-mirror-cargo-unset) | ソースを元の公式のものに戻す |


### x mirror cargo ls

利用可能なミラーソースを一覧表示する


- **使用方法**:

```sh
x mirror cargo ls
```

### x mirror cargo current

現在のミラーソースの URL を取得する


- **使用方法**:

```sh
x mirror cargo current
```

### x mirror cargo set

ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する


- **使用方法**:

```sh
x mirror cargo set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソースの名前 |


### x mirror cargo unset

ソースを元の公式のものに戻す


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mirror cargo unset ls](#x-mirror-cargo-unset-ls) | 利用可能なロールバック元を一覧表示する |


### x mirror cargo unset ls

利用可能なロールバック元を一覧表示する


- **使用方法**:

```sh
x mirror cargo unset ls
```
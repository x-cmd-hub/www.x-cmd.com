---
url: /ja/mod/mirror/yum.md
---
# x mirror yum

centos/redhat 用の yum ミラーを設定する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mirror yum ls](#x-mirror-yum-ls) | 利用可能なミラーソースを一覧表示する |
| [x mirror yum current](#x-mirror-yum-current) | 現在のミラーソースの URL を取得する |
| [x mirror yum set](#x-mirror-yum-set) | ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する |
| [x mirror yum unset](#x-mirror-yum-unset) | ソースを元の公式のものに戻す |


### x mirror yum ls

利用可能なミラーソースを一覧表示する


- **使用方法**:

```sh
x mirror yum ls
```

### x mirror yum current

現在のミラーソースの URL を取得する


- **使用方法**:

```sh
x mirror yum current
```

### x mirror yum set

ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する


- **使用方法**:

```sh
x mirror yum set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソースの名前 |


### x mirror yum unset

ソースを元の公式のものに戻す


- **使用方法**:

```sh
x mirror yum unset
```
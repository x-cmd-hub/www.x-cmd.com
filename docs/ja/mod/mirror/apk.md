---
url: /ja/mod/mirror/apk.md
---
# x mirror apk

alpine 用の apk ミラーを設定する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mirror apk ls](#x-mirror-apk-ls) | 利用可能なミラーソースを一覧表示する |
| [x mirror apk current](#x-mirror-apk-current) | 現在のミラーソースの URL を取得する |
| [x mirror apk set](#x-mirror-apk-set) | ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する |
| [x mirror apk unset](#x-mirror-apk-unset) | ソースを元の公式のものに戻す |


### x mirror apk ls

利用可能なミラーソースを一覧表示する


- **使用方法**:

```sh
x mirror apk ls
```

### x mirror apk current

現在のミラーソースの URL を取得する


- **使用方法**:

```sh
x mirror apk current
```

### x mirror apk set

ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する


- **使用方法**:

```sh
x mirror apk set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソースの名前 |


### x mirror apk unset

ソースを元の公式のものに戻す


- **使用方法**:

```sh
x mirror apk unset
```
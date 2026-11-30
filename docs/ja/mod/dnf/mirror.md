---
url: /ja/mod/dnf/mirror.md
---
# x dnf mirror

debian/ubuntu 用の dnf ミラー設定

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x dnf mirror ls](#x-dnf-mirror-ls) | 利用可能なミラーソースを一覧表示する |
| [x dnf mirror current](#x-dnf-mirror-current) | 現在のミラーソースの URL を取得する |
| [x dnf mirror set](#x-dnf-mirror-set) | ミラーソースを設定する: 現在のミラーソースから 1 つを選んで適用する |
| [x dnf mirror unset](#x-dnf-mirror-unset) | ソースを元の公式ソースに戻す |


### x dnf mirror ls

利用可能なミラーソースを一覧表示する


- **使用方法**:

```sh
x dnf mirror ls
```

### x dnf mirror current

現在のミラーソースの URL を取得する


- **使用方法**:

```sh
x dnf mirror current
```

### x dnf mirror set

ミラーソースを設定する: 現在のミラーソースから 1 つを選んで適用する


- **使用方法**:

```sh
x dnf mirror set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソース名 |


### x dnf mirror unset

ソースを元の公式ソースに戻す


- **使用方法**:

```sh
x dnf mirror unset
```
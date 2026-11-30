---
url: /ja/mod/yum/mirror.md
---
# x yum mirror

Debian/Ubuntu 用の yum ミラーの設定

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x yum mirror ls](#x-yum-mirror-ls) | 利用可能なミラーサーバーを一覧表示 |
| [x yum mirror current](#x-yum-mirror-current) | 現在のミラーサーバーの URL を取得 |
| [x yum mirror set](#x-yum-mirror-set) | ミラーを設定する。現在の一覧から 1 つを選んで適用する |
| [x yum mirror unset](#x-yum-mirror-unset) | ソースを元の公式のものに戻す |


### x yum mirror ls

利用可能なミラーサーバーを一覧表示


- **使用方法**:

```sh
x yum mirror|--xmirror ls
```

### x yum mirror current

現在のミラーサーバーの URL を取得


- **使用方法**:

```sh
x yum mirror|--xmirror current
```

### x yum mirror set

ミラーを設定する。現在の一覧から 1 つを選んで適用する


- **使用方法**:

```sh
x yum mirror|--xmirror set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーサーバーの名前 |


### x yum mirror unset

ソースを元の公式のものに戻す


- **使用方法**:

```sh
x yum mirror|--xmirror unset
```
---
url: /ja/mod/shodan/internetdb.md
---
# x shodan internetdb

Shodan のネットワークデータベースで指定した IP アドレスの情報を調べる

## 使用例

現在のホストの公開 IP に関する情報を取得する

```sh
x shodan idb
```

8.8.8.8 に関する情報を取得する

```sh
x shodan idb 8.8.8.8
```

## 使用方法

```sh
x shodan internetdb|idb <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | IP を指定します。IP を指定しない場合、プログラムは自動的に `x shodan ip` を使用して現在のホストの外部 IP を取得し、検索を実行します。 |

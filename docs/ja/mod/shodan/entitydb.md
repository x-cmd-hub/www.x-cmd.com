---
url: /ja/mod/shodan/entitydb.md
---
# x shodan entitydb

米国上場企業の情報を照会する

## 使用例

上場中の米国企業を一覧表示します

```sh
x shodan entitydb ls
```

ネットワークデータベースで GOOGL Inc. の情報を検索します

```sh
x shodan entitydb search GOOGL
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shodan entitydb ls](#x-shodan-entitydb-ls) | 上場中の米国企業を一覧表示します |
| [x shodan entitydb search](#x-shodan-entitydb-search) | 米国企業を検索する |


### x shodan entitydb ls

上場中の米国企業を一覧表示します


- **使用方法**:

```sh
x shodan entitydb ls
```

### x shodan entitydb search

米国企業を検索する


- **使用方法**:

```sh
x shodan entitydb search <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 企業名またはIDを指定します |

---
url: /ja/mod/shodan/dns.md
---
# x shodan dns

DNS の表示

## 使用例

shodan.io のすべてのサブドメインとその他の DNS レコードを取得する

```sh
x shodan dns domain shodan.io
```

8.8.8.8 の IP アドレスのリストで定義されているホスト名を探す

```sh
x shodan dns rev 8.8.8.8
```

指定されたホスト名 google.com と facebook.com の IP アドレスを探す

```sh
x shodan dns res google.com facebook.com
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shodan dns domain](#x-shodan-dns-domain) | 指定したドメインのすべてのサブドメインとその他の DNS エントリを取得します。1 回の検索につき 1 クエリのクレジットを使用します。 |
| [x shodan dns resolve](#x-shodan-dns-resolve) | 指定されたホスト名リストの IP アドレスを調べる |
| [x shodan dns reverse](#x-shodan-dns-reverse) | 指定された IP アドレスのリストに対して定義されたホスト名を調べる |


### x shodan dns domain

指定したドメインのすべてのサブドメインとその他の DNS エントリを取得します。1 回の検索につき 1 クエリのクレジットを使用します。


- **使用方法**:

```sh
x shodan dns domain|d <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ドメインを指定する |


### x shodan dns resolve

指定されたホスト名リストの IP アドレスを調べる


- **使用方法**:

```sh
x shodan dns resolve|res <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 1 つ以上のホスト名を指定する (例: google.com facebook.com) |


### x shodan dns reverse

指定された IP アドレスのリストに対して定義されたホスト名を調べる


- **使用方法**:

```sh
x shodan dns reverse|rev <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 1 つ以上の IP を指定する (例: 8.8.8.8 1.1.1.1) |

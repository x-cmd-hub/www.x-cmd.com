---
url: /ja/mod/shodan/cpe.md
---
# x shodan cpe

指定した製品に基づいて CPE 2.3 辞書を取得する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shodan cpe search](#x-shodan-cpe-search) | 指定した製品に基づく CPE 2.3 ディクショナリを取得します |
| [x shodan cpe count](#x-shodan-cpe-count) | 該当する件数を表示します |


### x shodan cpe search

指定した製品に基づく CPE 2.3 ディクショナリを取得します


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x shodan cpe search --product](#x-shodan-cpe-search-product) | CVE 情報を取得するための製品名 |
| [x shodan cpe search --skip](#x-shodan-cpe-search-skip) | 結果集合でスキップする CVE の数。（デフォルトは 0） |
| [x shodan cpe search --limit](#x-shodan-cpe-search-limit) | 1 回のクエリで返される CVE の最大数（デフォルトは 1000） |


### x shodan cpe search --product

CVE 情報を取得するための製品名


- **使用方法**:

```sh
x shodan cpe search --product <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 製品名 |


### x shodan cpe search --skip

結果集合でスキップする CVE の数。（デフォルトは 0）


- **使用方法**:

```sh
x shodan cpe search --skip <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 数値 |


### x shodan cpe search --limit

1 回のクエリで返される CVE の最大数（デフォルトは 1000）


- **使用方法**:

```sh
x shodan cpe search --limit <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 数値 |


### x shodan cpe count

該当する件数を表示します


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x shodan cpe count --product](#x-shodan-cpe-count-product) | CVE 情報を取得するための製品名 |


### x shodan cpe count --product

CVE 情報を取得するための製品名


- **使用方法**:

```sh
x shodan cpe count --product <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 製品名 |

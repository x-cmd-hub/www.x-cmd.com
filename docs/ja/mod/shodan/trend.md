---
url: /ja/mod/shodan/trend.md
---
# x shodan trend

Shodan Trends は Shodan の履歴結果の月ごとの内訳を提供します

## 使用例

検索で使用できるすべてのフィルタを一覧表示する

```sh
x shodan trend filter
```

プロパティの上位値の分布を取得できるファセットの一覧を返します。

```sh
x shodan trend facets
```

検索条件がポート 22 のときの月ごとの検索回数を取得する

```sh
x shodan trend search port:22
```

Shodan Trends 検索で、特定の国における Nginx 製品の利用状況を調べる

```sh
x shodan trend search -- product:nginx country
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shodan trend search](#x-shodan-trend-search) | Shodan Trends は Shodan の履歴検索結果を月別に細分して表示します |


### x shodan trend search

Shodan Trends は Shodan の履歴検索結果を月別に細分して表示します


- **使用方法**:

```sh
x shodan trend search [OPTIONS] [SUB_COMMAND]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--` |  |  |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x shodan trend search filter](#x-shodan-trend-search-filter) | 検索で使用できるすべてのフィルタを一覧表示する |
| [x shodan trend search facets](#x-shodan-trend-search-facets) | プロパティの上位値の分布を取得できるファセットの一覧を返します。 |


### x shodan trend search filter

検索で使用できるすべてのフィルタを一覧表示する


- **使用方法**:

```sh
x shodan trend search filter [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | 生の JSON データを出力する |


### x shodan trend search facets

プロパティの上位値の分布を取得できるファセットの一覧を返します。


- **使用方法**:

```sh
x shodan trend search facets [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | 生の JSON データを出力する |

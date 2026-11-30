---
url: /ja/mod/dbnomics/series.md
---
# x dbnomics series

時系列を照会する

## 使用例

例: ECB/CIS データセットのすべてのシリーズを一覧表示

```sh
x dbnomics series ECB CIS
```

例: 観測値を含める

```sh
x dbnomics series --observations ECB CIS
```

例: 特定のシリーズの観測値を取得

```sh
x dbnomics series --observations ECB CIS A.S0.N.F_CEC_CGG_D0.F
```

## 使用方法

```sh
x dbnomics series [FLAGS] <#1> <#2> <#3>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 提供元コード |
| `#2` | データセットコード |
| `#3` | シリーズコード（任意） |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--observations` | 観測値を返す |
| `--facets` | 次元のファセットを返す |
| `--no-metadata` | メタデータを返さない |
| `--format` | 出力形式 (json, csv) |
| `--align-periods` | すべての系列で期間を揃える |
| `--dimensions` | 次元の絞り込み JSON オブジェクト |
| `--q` | 全文検索クエリ |
| `--limit` | 返す項目数 (最大 1000) |
| `--offset` | スキップする項目数 |

---
url: /ja/mod/dbnomics/search.md
---
# x dbnomics search

データセットの全文検索


::: tip
検索結果はしばしば不正確です。データを探すには provider → dataset → series の経路を優先してください。
:::


## 使用例

例: GDP France を検索

```sh
x dbnomics search "GDP France"
```

例: 検索結果を JSON で出力（プログラム処理向け）

```sh
x dbnomics search --json "unemployment"
```

## 使用方法

```sh
x dbnomics search [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 検索キーワード |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--limit` | 返す項目数 (最大 100) |
| `--offset` | スキップする項目数 |

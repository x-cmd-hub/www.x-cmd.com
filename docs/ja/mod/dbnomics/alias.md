---
url: /ja/mod/dbnomics/alias.md
---
# x dbnomics alias

定義済みインジケーターのエイリアス表を表示

## 使用例

例: 定義済みエイリアスをすべて一覧表示

```sh
x dbnomics alias
```

例: CPI 関連のエイリアスを検索

```sh
x dbnomics alias cpi
```

例: CSV 形式での出力（表計算ソフトやスクリプト向け）

```sh
x dbnomics alias --csv
```

## 使用方法

```sh
x dbnomics alias [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 検索キーワード（任意） |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--csv` | CSV 形式で出力 |
| `--tsv` | TSV 形式で出力 |
| `--json` | JSON 形式で出力 |

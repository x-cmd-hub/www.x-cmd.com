---
url: /ja/mod/dbnomics/dataset.md
---
# x dbnomics dataset

データセットを照会する

## 使用例

例: ECB のデータセットをすべて一覧表示

```sh
x dbnomics dataset ECB
```

例: データセットを 20 件までに制限

```sh
x dbnomics dataset --limit 20 ECB
```

例: ECB/CIS データセットの詳細を取得

```sh
x dbnomics dataset ECB CIS
```

## 使用方法

```sh
x dbnomics dataset [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 提供元コード |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--limit` | 返される項目数 |
| `--offset` | スキップする項目数 |

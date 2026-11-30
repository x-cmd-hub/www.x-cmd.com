---
url: /ja/mod/ossinsight/collection.md
---
# x ossinsight collection

collection データを取得

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ossinsight collection ls](#x-ossinsight-collection-ls) | すべての collection を表示 |
| [x ossinsight collection hot](#x-ossinsight-collection-hot) | 人気の collection を表示 |
| [x ossinsight collection ranking](#x-ossinsight-collection-ranking) | collection の repository ランキングを取得 |
| [x ossinsight collection repos](#x-ossinsight-collection-repos) | collection の repository を表示 |


### x ossinsight collection ls

すべての collection を表示


- **使用例**:

すべての collection を表示 (既定の対話型テーブル)

```sh
x ossinsight collection ls
```

collection を CSV 形式で表示

```sh
x ossinsight collection ls --csv
```

collection を TSV 形式で表示

```sh
x ossinsight collection ls --tsv
```

collection を JSON 形式で表示

```sh
x ossinsight collection ls --json
```

collection を YAML 形式で表示

```sh
x ossinsight collection ls --yml
```

- **使用方法**:

```sh
x ossinsight collection ls
```

### x ossinsight collection hot

人気の collection を表示


- **使用例**:

人気の collection を表示 (既定の対話型テーブル)

```sh
x ossinsight collection hot
```

人気の collection を CSV 形式で表示

```sh
x ossinsight collection hot --csv
```

人気の collection を JSON 形式で表示

```sh
x ossinsight collection hot --json
```

- **使用方法**:

```sh
x ossinsight collection hot
```

### x ossinsight collection ranking

collection の repository ランキングを取得


- **使用例**:

スター数による collection ランキングを取得

```sh
x ossinsight collection ranking <collection-id> --type stars
```

issue 数による collection ランキングを取得

```sh
x ossinsight collection ranking <collection-id> --type issues
```

PR 数による collection ランキングを取得

```sh
x ossinsight collection ranking <collection-id> --type prs
```

90 日間のランキングを取得

```sh
x ossinsight collection ranking <collection-id> --period 90d
```

- **使用方法**:

```sh
x ossinsight collection ranking
```

### x ossinsight collection repos

collection の repository を表示


- **使用例**:

collection の repository を取得

```sh
x ossinsight collection repos <collection-id>
```

repository の 2 ページ目を取得

```sh
x ossinsight collection repos <collection-id> --page 2
```

1 ページ 50 件

```sh
x ossinsight collection repos <collection-id> --page-size 50
```

- **使用方法**:

```sh
x ossinsight collection repos
```
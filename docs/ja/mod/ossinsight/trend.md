---
url: /ja/mod/ossinsight/trend.md
---
# x ossinsight trend

人気の repository を取得

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ossinsight trend ls](#x-ossinsight-trend-ls) | 人気の repository を表示 |


### x ossinsight trend ls

人気の repository を表示


- **使用例**:

人気の repository を表示 (既定の対話型テーブル)

```sh
x ossinsight trend ls
```

7 日間の人気の repository を取得

```sh
x ossinsight trend ls --period 7d
```

30 日間の人気の repository を取得

```sh
x ossinsight trend ls --period 30d
```

Python 言語で絞り込み

```sh
x ossinsight trend ls --language python
```

人気の repository を CSV 形式で表示

```sh
x ossinsight trend ls --csv
```

人気の repository を JSON 形式で表示

```sh
x ossinsight trend ls --json
```

人気の repository の 2 ページ目を取得

```sh
x ossinsight trend ls --page 2
```

- **使用方法**:

```sh
x ossinsight trend ls
```
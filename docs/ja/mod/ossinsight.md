---
url: /ja/mod/ossinsight.md
---
# x ossinsight

ossinsight の CLI


::: tip OSSInsight は GitHub 上のオープンソースプロジェクトに関するインサイトを提供します。
API ベース: https://api.ossinsight.io/v1
- 人気のリポジトリを取得するには `x ossinsight trend ls` を使用します
- collection の一覧を取得するには `x ossinsight collection ls` を使用します
- スターの統計を取得するには `x ossinsight stargazer ls <repo>` を使用します
:::


## 使用例

すべての collection を表示 (既定の対話型テーブル)

```sh
x ossinsight collection ls
```

人気の collection を表示

```sh
x ossinsight collection hot
```

collection の repository ランキングを取得

```sh
x ossinsight collection ranking <id> --type stars
```

collection の repository を表示

```sh
x ossinsight collection repos <id>
```

人気の repository を表示 (既定の対話型テーブル)

```sh
x ossinsight trend ls
```

7 日間の人気の repository を取得

```sh
x ossinsight trend ls --period 7d
```

Python 言語で絞り込み

```sh
x ossinsight trend ls --language python
```

ある repository のスター一覧を取得

```sh
x ossinsight stargazer ls <owner/repo>
```

スターの国別分布を取得

```sh
x ossinsight stargazer countries <owner/repo>
```

スター履歴のトレンドを取得

```sh
x ossinsight stargazer history <owner/repo>
```

スターの組織別分布を取得

```sh
x ossinsight stargazer orgs <owner/repo>
```

issue 作成者を表示

```sh
x ossinsight issue ls <owner/repo>
```

issue 作成者の国別分布を取得

```sh
x ossinsight issue countries <owner/repo>
```

issue 作成履歴を取得

```sh
x ossinsight issue history <owner/repo>
```

issue 作成者の組織別分布を取得

```sh
x ossinsight issue orgs <owner/repo>
```

PR 作成者を表示

```sh
x ossinsight pr ls <owner/repo>
```

PR 作成者の国別分布を取得

```sh
x ossinsight pr countries <owner/repo>
```

PR 作成履歴を取得

```sh
x ossinsight pr history <owner/repo>
```

PR 作成者の組織別分布を取得

```sh
x ossinsight pr orgs <owner/repo>
```

現在の設定を表示

```sh
x ossinsight cfg ls
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ossinsight cfg](/ja/mod/ossinsight/cfg.md) | ossinsight モジュールの設定を管理する |
| [x ossinsight collection](/ja/mod/ossinsight/collection.md) | collection データを取得 |
| [x ossinsight trend](/ja/mod/ossinsight/trend.md) | 人気の repository を取得 |
| [x ossinsight stargazer](/ja/mod/ossinsight/stargazer.md) | repository のスター データを取得 |
| [x ossinsight issue](/ja/mod/ossinsight/issue.md) | repository の issue 作成者データを取得 |
| [x ossinsight pr](/ja/mod/ossinsight/pr.md) | repository の PR 作成者データを取得 |

---
url: /ja/mod/ossinsight/pr.md
---
# x ossinsight pr

repository の PR 作成者データを取得

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ossinsight pr ls](#x-ossinsight-pr-ls) | PR 作成者を表示 |
| [x ossinsight pr countries](#x-ossinsight-pr-countries) | PR 作成者の国別分布を取得 |
| [x ossinsight pr history](#x-ossinsight-pr-history) | PR 作成履歴のトレンドを取得 |
| [x ossinsight pr orgs](#x-ossinsight-pr-orgs) | PR 作成者の組織別分布を取得 |


### x ossinsight pr ls

PR 作成者を表示


- **使用例**:

PR 作成者リストを取得

```sh
x ossinsight pr ls <owner/repo>
```

30 日間の作成者を取得

```sh
x ossinsight pr ls <owner/repo> --period 30d
```

CSV 形式で取得

```sh
x ossinsight pr ls <owner/repo> --csv
```

JSON 形式で取得

```sh
x ossinsight pr ls <owner/repo> --json
```

- **使用方法**:

```sh
x ossinsight pr ls
```

### x ossinsight pr countries

PR 作成者の国別分布を取得


- **使用例**:

PR 作成者の国別分布を取得

```sh
x ossinsight pr countries <owner/repo>
```

JSON 形式で取得

```sh
x ossinsight pr countries <owner/repo> --json
```

- **使用方法**:

```sh
x ossinsight pr countries
```

### x ossinsight pr history

PR 作成履歴のトレンドを取得


- **使用例**:

PR 作成履歴を取得

```sh
x ossinsight pr history <owner/repo>
```

JSON 形式で取得

```sh
x ossinsight pr history <owner/repo> --json
```

- **使用方法**:

```sh
x ossinsight pr history
```

### x ossinsight pr orgs

PR 作成者の組織別分布を取得


- **使用例**:

PR 作成者の組織別分布を取得

```sh
x ossinsight pr orgs <owner/repo>
```

JSON 形式で取得

```sh
x ossinsight pr orgs <owner/repo> --json
```

- **使用方法**:

```sh
x ossinsight pr orgs
```
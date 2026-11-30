---
url: /ja/mod/ossinsight/issue.md
---
# x ossinsight issue

repository の issue 作成者データを取得

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ossinsight issue ls](#x-ossinsight-issue-ls) | issue 作成者を表示 |
| [x ossinsight issue countries](#x-ossinsight-issue-countries) | issue 作成者の国別分布を取得 |
| [x ossinsight issue history](#x-ossinsight-issue-history) | issue 作成履歴のトレンドを取得 |
| [x ossinsight issue orgs](#x-ossinsight-issue-orgs) | issue 作成者の組織別分布を取得 |


### x ossinsight issue ls

issue 作成者を表示


- **使用例**:

issue 作成者リストを取得

```sh
x ossinsight issue ls <owner/repo>
```

30 日間の作成者を取得

```sh
x ossinsight issue ls <owner/repo> --period 30d
```

CSV 形式で取得

```sh
x ossinsight issue ls <owner/repo> --csv
```

JSON 形式で取得

```sh
x ossinsight issue ls <owner/repo> --json
```

- **使用方法**:

```sh
x ossinsight issue ls
```

### x ossinsight issue countries

issue 作成者の国別分布を取得


- **使用例**:

issue 作成者の国別分布を取得

```sh
x ossinsight issue countries <owner/repo>
```

JSON 形式で取得

```sh
x ossinsight issue countries <owner/repo> --json
```

- **使用方法**:

```sh
x ossinsight issue countries
```

### x ossinsight issue history

issue 作成履歴のトレンドを取得


- **使用例**:

issue 作成履歴を取得

```sh
x ossinsight issue history <owner/repo>
```

JSON 形式で取得

```sh
x ossinsight issue history <owner/repo> --json
```

- **使用方法**:

```sh
x ossinsight issue history
```

### x ossinsight issue orgs

issue 作成者の組織別分布を取得


- **使用例**:

issue 作成者の組織別分布を取得

```sh
x ossinsight issue orgs <owner/repo>
```

JSON 形式で取得

```sh
x ossinsight issue orgs <owner/repo> --json
```

- **使用方法**:

```sh
x ossinsight issue orgs
```
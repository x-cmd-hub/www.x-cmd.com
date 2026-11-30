---
url: /ja/mod/ossinsight/stargazer.md
---
# x ossinsight stargazer

repository のスター データを取得

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ossinsight stargazer ls](#x-ossinsight-stargazer-ls) | repository のスターを表示 |
| [x ossinsight stargazer countries](#x-ossinsight-stargazer-countries) | スターの国別分布を取得 |
| [x ossinsight stargazer history](#x-ossinsight-stargazer-history) | スター履歴のトレンドを取得 |
| [x ossinsight stargazer orgs](#x-ossinsight-stargazer-orgs) | スターの組織別分布を取得 |


### x ossinsight stargazer ls

repository のスターを表示


- **使用例**:

ある repository のスター一覧を取得

```sh
x ossinsight stargazer ls <owner/repo>
```

30 日間のスターを取得

```sh
x ossinsight stargazer ls <owner/repo> --period 30d
```

スターを CSV 形式で取得

```sh
x ossinsight stargazer ls <owner/repo> --csv
```

スターを JSON 形式で取得

```sh
x ossinsight stargazer ls <owner/repo> --json
```

- **使用方法**:

```sh
x ossinsight stargazer ls
```

### x ossinsight stargazer countries

スターの国別分布を取得


- **使用例**:

スターの国別分布を取得

```sh
x ossinsight stargazer countries <owner/repo>
```

7 日間の分布を取得

```sh
x ossinsight stargazer countries <owner/repo> --period 7d
```

JSON 形式で取得

```sh
x ossinsight stargazer countries <owner/repo> --json
```

- **使用方法**:

```sh
x ossinsight stargazer countries
```

### x ossinsight stargazer history

スター履歴のトレンドを取得


- **使用例**:

スター履歴を取得

```sh
x ossinsight stargazer history <owner/repo>
```

30 日間の履歴を取得

```sh
x ossinsight stargazer history <owner/repo> --period 30d
```

JSON 形式で取得

```sh
x ossinsight stargazer history <owner/repo> --json
```

- **使用方法**:

```sh
x ossinsight stargazer history
```

### x ossinsight stargazer orgs

スターの組織別分布を取得


- **使用例**:

スターの組織別分布を取得

```sh
x ossinsight stargazer orgs <owner/repo>
```

2 ページ目を取得

```sh
x ossinsight stargazer orgs <owner/repo> --page 2
```

JSON 形式で取得

```sh
x ossinsight stargazer orgs <owner/repo> --json
```

- **使用方法**:

```sh
x ossinsight stargazer orgs
```
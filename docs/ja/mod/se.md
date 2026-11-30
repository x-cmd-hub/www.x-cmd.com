---
url: /ja/mod/se.md
---
# x se

Stack Exchange を検索・閲覧する

## 使用例

例: 'how to use jq' に関する質問を検索する

```sh
x se search "how to use jq"
```

例: Ask Ubuntu で bash の質問を検索する

```sh
x se :au "bash loop"
```

例: Stack Overflow で python json を検索する

```sh
x se :so "python json"
```

例: ID 75261408 の質問の回答を取得する

```sh
x se question 75261408
```

例: 質問の回答を対話的に閲覧する

```sh
x se question --app 75261408
```

例: 質問のすべての回答を取得する

```sh
x se question --showall 75261408
```

例: ID を指定して回答を取得する

```sh
x se answer 75261409
```

例: 対応しているすべてのサイトを一覧表示する

```sh
x se site ls
```

例: stackoverflow サイトのドメインを表示する

```sh
x se site domain stackoverflow
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x se search](/ja/mod/se/search.md) | 条件を満たす質問を検索する |
| [x se question](/ja/mod/se/question.md) | 質問の回答を取得する |
| [x se answer](/ja/mod/se/answer.md) | 指定された回答を取得する |
| [x se site](/ja/mod/se/site.md) | サイトの一覧を表示する |
| [x se ddgo](/ja/mod/se/ddgo.md) | DuckDuckGo を使って Stack Exchange estead で関連情報を検索する |

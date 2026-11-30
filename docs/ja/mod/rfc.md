---
url: /ja/mod/rfc.md
---
# x rfc

RFC 文档は幅広いインターネット プロトコル、手続き、プロセス、概念を扱っており、インターネット標準と実践のための主要な文書群です。

## 使用例

パイプ時の既定出力は TSV です — grep/awk などにそのまま渡せます

```sh
x rfc ls
```

Excel/pandas での取り込み用に CSV を出力する

```sh
x rfc ls --csv
```

対話的な TUI で RFC ドキュメントを閲覧する

```sh
x rfc ls --app
```

RFC 1003 文書の内容を表示する

```sh
x rfc txt 1003
```

RFC のサイトで csv を検索する

```sh
x rfc : csv
```

AI による HTTP プロトコルの検索

```sh
x rfc :: http protocol
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x rfc ls](/ja/mod/rfc/ls.md) | すべての RFC ドキュメントを一覧する |
| [x rfc txt](/ja/mod/rfc/txt.md) | RFC ドキュメントを表示する |
| [x rfc ddgo](/ja/mod/rfc/ddgo.md) | RFC のサイトで指定した内容を検索する |
| [x rfc ddgoai](/ja/mod/rfc/ddgoai.md) | RFC のサイトで特定のコンテンツを検索し、AI で要約する |

---
url: /ja/mod/mankier.md
---
# x mankier

ManKier API を使って ManKier の man ページを検索・閲覧するコマンドラインクライアントツールです。ManKier の詳細は https://www.mankier.com/about をご覧ください

## 使用例

"例: tar コマンドとそのオプションを説明する"

```sh
x mankier explain "tar -czvf"
```

"例: 'jq -cr' コマンドのオプションを説明する"

```sh
x mankier explain jq -cr
```

"例: 'ls' で始まる man ページを検索する"

```sh
x mankier query ls
```

"例: 対話型 UI で regex に関する man ページを検索する"

```sh
x mankier query --app regex
```

"例: jq.1 の詳細な man ページを取得する"

```sh
x mankier page jq.1
```

"例: DDGo を使って ManKier サイトで nvme を検索する"

```sh
x mankier : nvme
```

"例: tar の man ページから NAME セクションの内容を取得する"

```sh
x mankier section NAME tar
```

"例: tar の man ページのすべての関連リンクを取得する"

```sh
x mankier ref tar
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mankier explain](/ja/mod/mankier/explain.md) | shell コマンドを説明する |
| [x mankier query](/ja/mod/mankier/query.md) | man ページを検索する |
| [x mankier page](/ja/mod/mankier/page.md) | man ページの詳細を取得する |
| [x mankier section](/ja/mod/mankier/section.md) | man ページのセクションの内容を取得する |
| [x mankier ref](/ja/mod/mankier/ref.md) | man ページへのおよび man ページからのすべてのリンクを取得する |
| [x mankier ddgo](/ja/mod/mankier/ddgo.md) | DuckDuckGo を使って ManKier ウェブサイト上の関連情報を検索する |

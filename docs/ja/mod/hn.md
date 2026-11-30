---
url: /ja/mod/hn.md
---
# x hn

コマンドラインで Hacker News を閲覧します。デフォルトではトップ投稿を表示します。o と u で HN と記事のリンクを開けます

## 使用例

例: HN のトップ投稿を表示する

```sh
x hn
```

例: HN の最新投稿を表示する

```sh
x hn new
```

例: HN のベスト投稿を表示する

```sh
x hn best
```

例: HN の質問投稿を表示する

```sh
x hn ask
```

例: HN のショー投稿を表示する

```sh
x hn show
```

例: HN の求人投稿を表示する

```sh
x hn job
```

例: Hacker News で nodejs を検索する

```sh
x hn : nodejs
```

例: AI を活用した llama3 の検索

```sh
x hn :: llama3
```

例: ID 12345 の投稿を表示する

```sh
x hn item 12345
```

例: ユーザー dang のプロフィールを表示する

```sh
x hn user dang
```

例: ユーザー dang の h-index を計算する

```sh
x hn hi dang
```

例: トップ投稿 11-20 を JSON 形式で表示する

```sh
x hn top --json 11,20
```

例: ベスト投稿をプレビューモードで表示する

```sh
x hn best --preview
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hn new](/ja/mod/hn/new.md) | HN の最新投稿を表示する |
| [x hn top](/ja/mod/hn/top.md) | HN のトップ投稿を表示する |
| [x hn best](/ja/mod/hn/best.md) | HN のベスト投稿を表示する |
| [x hn ask](/ja/mod/hn/ask.md) | HN の質問投稿を表示する |
| [x hn show](/ja/mod/hn/show.md) | HN のショー投稿を表示する |
| [x hn job](/ja/mod/hn/job.md) | HN の求人投稿を表示する |
| [x hn item](/ja/mod/hn/item.md) | 指定した投稿の内容を表示する |
| [x hn user](/ja/mod/hn/user.md) | ユーザーデータの情報を表示する |
| [x hn hi](/ja/mod/hn/hi.md) | ユーザーの h-index を計算する |
| [x hn init](/ja/mod/hn/init.md) | 対話モードで設定を初期化する |
| [x hn cfg](/ja/mod/hn/cfg.md) | データの保存期間、データ場所、プロキシなどの設定項目を管理します |
| [x hn cur](/ja/mod/hn/cur.md) | 現在のセッションの既定値の管理 |
| [x hn ddgo](/ja/mod/hn/ddgo.md) | DuckDuckGo を使って Hacker News のウェブサイトで情報を検索する |
| [x hn ddgoai](/ja/mod/hn/ddgoai.md) | DuckDuckGo と AI を使って Hacker News のウェブサイトで情報を検索する |

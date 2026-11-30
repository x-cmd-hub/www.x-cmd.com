---
url: /ja/mod/wkp.md
---
# x wkp

ウィキペディアを検索し、要約を取得する

## 使用例

例: ウィキペディアで 'AI' を検索する

```sh
x wkp search AI
```

例: ウィキペディアで 'AI' を検索する

```sh
x wkp search AI --app
```

例: 対話型 UI で検索する

```sh
x wkp extract OpenAI
```

例: 'OpenAI' の記事要約を取得する

```sh
x wkp hop Python
```

例: 検索して最初の結果の要約を表示する

```sh
x wkp suggest pythen
```

例: 'pythen' の検索候補を取得する

```sh
x wkp : OpenAI
```

例: DDGo 経由でウィキペディア上で OpenAI を検索する

```sh
x wkp open Linux
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x wkp extract](/ja/mod/wkp/extract.md) | ページから要約を取得する |
| [x wkp search](/ja/mod/wkp/search.md) | タイトルでウィキペディアのページを検索する |
| [x wkp suggest](/ja/mod/wkp/suggest.md) | クエリに対するウィキペディアの検索候補を取得する |
| [x wkp hop](/ja/mod/wkp/hop.md) | ページタイトルを検索し、最初の結果の要約を出力する |
| [x wkp ddgo](/ja/mod/wkp/ddgo.md) | DuckDuckGo を使ってウィキペディアのサイトで関連情報を検索する |
| [x wkp open](/ja/mod/wkp/open.md) | 検索したウィキペディアのページを既定のブラウザで開く |
| [x wkp init](/ja/mod/wkp/init.md) | 対話モードで設定を初期化する |
| [x wkp --cur](/ja/mod/wkp/--cur.md) | 現在のセッションのデフォルト値の管理 |
| [x wkp --cfg](/ja/mod/wkp/--cfg.md) | プロキシや API エンドポイントなど設定項目を管理する |

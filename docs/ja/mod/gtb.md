---
url: /ja/mod/gtb.md
---
# x gtb

グーテンベルク・プロジェクトで書籍を検索・閲覧する。グーテンベルク・プロジェクトについては https://www.gutenberg.org/ をご覧ください

## 使用例

例: 利用可能なすべての書籍を一覧表示する

```sh
x gtb
```

例: Dumas の関連图书を検索する

```sh
x gtb search Dumas
```

例: 対話型 UI で Shakespeare を検索する

```sh
x gtb search Shakespeare --app
```

例: ID 100 の書籍を対話的に閲覧する

```sh
x gtb show 100
```

例: ID 100 の書籍の原文を取得する

```sh
x gtb txt 100
```

例: ID 100 の書籍をブラウザで開く

```sh
x gtb open 100
```

例: DDGo で dumas を検索する

```sh
x gtb : dumas
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gtb search](/ja/mod/gtb/search.md) | 条件に合う書籍を検索する |
| [x gtb meta](/ja/mod/gtb/meta.md) | 書籍データの保存場所を取得し、すべての書籍を一覧表示する |
| [x gtb ddgo](/ja/mod/gtb/ddgo.md) | DuckDuckGo で情報を検索する |
| [x gtb txt](/ja/mod/gtb/txt.md) | 書籍の原文を取得する |
| [x gtb show](/ja/mod/gtb/show.md) | 書籍の内容を対話的に閲覧する |
| [x gtb open](/ja/mod/gtb/open.md) | 検索結果を既定のブラウザで開く |

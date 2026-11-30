---
url: /ja/mod/mankier/cookbook-1.md
---

# x mankier - ManKier の Man ページ検索・閲覧ツール

`x mankier` は、ManKier 上の Man ページを検索・閲覧するためのコマンドラインツールです。ManKier には大量の Unix コマンドの Man ページがあり、`x mankier` ならその情報に心地よくアクセスして活用できます。

## コマンドを解説する

`explain` または `e` コマンドでシェルコマンドを解説させます:

```bash
x mankier explain ls -l
```

これにより `ls -l` コマンドの解説が得られます。

## Man ページを検索する

`query` または `q` コマンドで Man ページを検索します:

```bash
x mankier query grep
```

これにより "grep" を含むすべての Man ページが検索されます。`-j`、`-c`、`-y` パラメータを使うと、結果をそれぞれ JSON、CSV、YAML 形式で出力できます。`--app` パラメータは結果を対話的な画面で表示します。

```bash
x mankier query -j grep
x mankier query -c grep
x mankier query -y grep
x mankier query --app grep
```

## Man ページの詳細を取得する

`page` コマンドで特定の Man ページの詳細情報を取得します:

```bash
x mankier page grep.1
```

これにより `grep` コマンドの Man ページの内容が返されます。同様に `-j` と `-y` パラメータで出力形式を制御できます。

```bash
x mankier page -j grep.1
x mankier page -y grep.1
```

## Man ページのセクション内容を取得する

`section` コマンドで Man ページの特定セクションの内容を取得します:

```bash
x mankier section grep.1 NAME
```

これにより `grep` コマンドの Man ページにある "NAME" セクションの内容が返されます。`--json` と `--txt` パラメータで出力形式を制御します。

## Man ページの参照情報を取得する

`ref` コマンドで、指定した Man ページへのリンクとそこから出ているリンクをすべて取得します:

```bash
x mankier ref grep.1
```

これにより `grep.1` の Man ページに関するすべてのリンク情報が返されます。`-j` パラメータで出力形式を制御できます。

## DuckDuckGo を使った検索

`ddgo` または `:` コマンドと DuckDuckGo を組み合わせると、ManKier のサイト上の情報を検索できます:

```bash
x mankier : awk
```

これにより DuckDuckGo を使って ManKier のサイトで "awk" に関する情報を検索します。

::: tip
ManKier は Unix コマンドの豊富な Man ページを提供しており、Linux/Unix コマンドを学ぶのにとても良い資料になります
:::

## 詳細情報

詳しくは [https://x-cmd.com/mod/mankier](https://x-cmd.com/mod/mankier) をご覧ください。

---
url: /ja/mod/se/cookbook-1.md
---

# x se - Stack Exchange 検索ツール

`x se` モジュールは、Stack Exchange ネットワーク上の質問と回答を効率的に検索・閲覧するための高性能なコマンドラインツールです。複数の検索方式に対応し、出力形式もさまざまなので、必要な情報をすばやく見つけられます。

## 初期設定（設定は不要）

`x se` モジュールは初期設定なしでそのまま使えます。

## 質問を検索する

`search` コマンド（または `s`）で、条件に合う質問を検索します。

```bash
x se search "how to use jq"
```

このコマンドは Stack Exchange ネットワーク上で "how to use jq" を含む質問を検索します。

`-j` または `--json` パラメータで JSON 形式、`-c` または `--csv` パラメータで CSV 形式、`--app` パラメータで対話式の UI に結果を表示できます。

```bash
x se search -j "how to use jq"  # JSON 出力
x se search -c "how to use jq"  # CSV 出力
x se search --app "how to use jq" # 対話式 UI
```

## サイトごとの検索

検索コマンドの後ろにサイトの略称を付けると、どの Stack Exchange サイトを検索するかを指定できます。たとえば Ask Ubuntu で "how to use jq" を検索するなら、こうします:

```bash
x se :au search "how to use jq"
```

対応しているすべてのサイト略称を見るには `x se site ls` コマンドを使います。`x se site domain <abbreviation>` なら、略称に対応する完全なドメイン名を表示することもできます。

## 質問の回答を取得する

`question` コマンド（または `q`）で、指定した質問の回答を取得します。質問の ID を指定する必要があります。

```bash
x se question 75261408
```

このコマンドは ID 75261408 の質問に対する回答を取得します。同様に `-j`、`-c`、`--app` パラメータで出力形式と表示方法を変えられます。`--showall` パラメータを使うと、採用された回答だけでなく、その質問のすべての回答を表示できます。

```bash
x se question --app 75261408 # 回答を対話式で表示
x se question --showall 75261408 # すべての回答を表示
```

## 指定した回答を取得する

`answer` コマンド（または `a`）で、指定した回答の詳細情報を取得します。回答の ID を指定する必要があります。

```bash
x se answer <answer_id>
```

## DuckDuckGo での検索

`x se ddgo` コマンドを使うと、DuckDuckGo を使って Stack Exchange のサイトで情報を検索できます。サイトの略称と検索内容を指定します。

```bash
x se ddgo :stackoverflow "how to use python"
```

このコマンドは DuckDuckGo を使って Stack Overflow で "how to use python" を検索します。

::: tip
x se は JSON、CSV、対話式 UI など複数の出力形式に対応しています
:::

## まとめ

`x se` モジュールは、Stack Exchange ネットワークを効率的に検索・閲覧するためのシンプルで使いやすいコマンドラインを用意しています。柔軟な検索オプションと多様な出力形式により、さまざまな利用ニーズにも応えられます。詳しい情報は [https://x-cmd.com/mod/se](https://x-cmd.com/mod/se) を参照してください。

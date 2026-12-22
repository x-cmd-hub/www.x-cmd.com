---
url: /ja/mod/gtb/cookbook-1.md
---

# x gtb - Project Gutenberg の電子書籍を検索・閲覧

`x gtb` モジュールは、Project Gutenberg の電子書籍を検索・閲覧するための便利なコマンドラインインターフェースを提供します。Project Gutenberg はパブリックドメインの書籍を多数収蔵する大規模なデジタルライブラリです。

## 書籍を検索する

`search` または `s` コマンドを使うと、条件に一致する書籍を検索できます。

```bash
x gtb search [keyword]
```

たとえば "Dumas" を含む書籍を検索するには:

```bash
x gtb search Dumas
```

`--csv` パラメータを使うと結果を CSV 形式で出力できます。`--app` パラメータを使うと対話的な UI で結果を確認できます:

```bash
x gtb search --csv Dumas  # CSV 形式で出力
x gtb search --app Dumas  # 対話的な UI で表示
```

## 書籍のメタデータを確認する

`meta` コマンドは、書籍データの保存場所を確認してすべての書籍を一覧できます:

```bash
x gtb meta
```

`which` サブコマンドで書籍データの保存場所を確認できます:

```bash
x gtb meta which
```

同様に `ls` サブコマンドはすべての書籍を一覧表示し、`--csv` と `--app` パラメータに対応しています:

```bash
x gtb meta ls  # すべての書籍を一覧表示
x gtb meta ls --csv # CSV 形式で出力
x gtb meta ls --app # 対話的な UI で表示
```

## DuckDuckGo で検索する

`x gtb : [keyword]` コマンドは DuckDuckGo を使って Project Gutenberg のサイトで関連情報を検索します:

```bash
x gtb : dumas  # DuckDuckGo で "dumas" を検索
```

## 書籍の本文を取得する

`txt` コマンドは指定した書籍の原文を取得できます:

```bash
x gtb txt [book_id]
```

たとえば ID 100 の書籍の本文を取得するには:

```bash
x gtb txt 100
```

## 対話的に書籍を閲覧する

`show` コマンドで書籍の内容を対話的に閲覧できます:

```bash
x gtb show [book_id]
```

たとえば ID 100 の書籍を対話的に閲覧するには:

```bash
x gtb show 100
```

## ブラウザで書籍を開く

`open` コマンドは書籍を既定のブラウザで開きます。EPUB、テキスト、メタデータの 3 形式に対応しています:

```bash
x gtb open [book_id] [--pub|--txt|--meta]
```

たとえば ID 100 の書籍の EPUB 版を既定のブラウザで開くには:

```bash
x gtb open 100 --pub
```

## クイックスタート

よく使う `x gtb` コマンドの例です:

::::ul
:::li `x gtb`
すべての書籍を一覧表示
:::

:::li `x gtb search Dumas`
"Dumas" を含む書籍を検索
:::

:::li `x gtb : dumas`
DuckDuckGo で "dumas" を検索
:::

:::li `x gtb show 100`
ID 100 の書籍の詳細情報を取得
:::
::::

::: tip
より多くのコマンド用法については公式ドキュメントを参照してください。
:::

より詳しい情報は [https://x-cmd.com](https://x-cmd.com) を訪れてください

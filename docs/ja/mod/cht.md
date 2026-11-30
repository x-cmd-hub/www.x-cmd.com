---
url: /ja/mod/cht.md
---
# x cht

コンテンツは cheat.sh 由来です。ヘルプドキュメントと比較すると、本モジュールは使い方に迷ったときにすぐ引ける、簡潔かつ包括的な使用例を提供します。

## 使用例

例: ls コマンドのチートシートを取得する

```sh
x cht ls
```

例: Python 言語のチートシートを取得する

```sh
x cht python
```

例: Python の hello に関するサンプルを取得する

```sh
x cht python/hello
```

例: 'python' を含むチートシートを検索する

```sh
x cht -s python
```

例: すべてのチートシートから 'python' を再帰的に検索する

```sh
x cht -s -r python
```

例: 'PYTHON' を大文字小文字を区別せず検索する

```sh
x cht -s -i PYTHON
```

例: '.py' を単語境界として検索する

```sh
x cht -s -b .py
```

例: 初心者向けの Python チートシートを取得する

```sh
x cht --learn python
```

例: Python のワンライナーツーク集を取得する

```sh
x cht 1line python
```

例: Python の奇妙なサンプル集を取得する

```sh
x cht weirdness python
```

例: 利用可能なすべてのチートシートを一覧表示する

```sh
x cht -l
```

例: cheat.sh の紹介と利用ガイドを表示する

```sh
x cht -i
```

## 使用方法

```sh
x cht [OPTIONS] [FLAGS] [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | コマンド名、プログラミング言語、チートシート（python/hello など） |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--1line`, `:1line`, `1line` |  | プログラミング言語向けワンライナーコード集 |
| `--weirdness` |  | プログラミング言語の奇妙なサンプル集 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-h`, `--help` | cht モジュールの使用ヘルプを表示する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cht :intro](/ja/mod/cht/:intro.md) | cheat.sh の紹介。重要な使い方の質問と回答をまとめています |
| [x cht :list](/ja/mod/cht/:list.md) | すべてのチートシートを一覧表示する |
| [x cht --search](/ja/mod/cht/--search.md) | キーワードで検索する |
| [x cht :learn](/ja/mod/cht/:learn.md) | その言語の学習開始-brain完璧な learn-x-in-minutes 言語チートシートを表示する |
| [x cht :h](/ja/mod/cht/:h.md) | cheat.sh のユーザーマニュアルを取得する |

---
url: /ja/mod/line.md
---
# x line

行指向の場面のための関数


::: tip
ほとんどのサブコマンドには、スクリプト用に結果を `x_` 変数に保存する `_` サフィックス版があります（例: `join_`、`count_`、`indexof_`）。
:::

::: tip
`x uni`、`x uno`、`x duo` は `x line uni`、`x line uno`、`x line duo` のショートカットです。行に対する集合演算です。
:::

::: tip
`from` と `split` の各ファミリーは外部コマンドを避けるために純シェルで実装しています。大きな文字列では `tr` を使ってください。
:::


## 使用例

行の重複を取り除く（`sort | uniq` より高速）。

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

行を区切り文字で結合する。

```sh
seq 5 | x line join ", "
```

各行を接頭辞と接尾辞で囲む。

```sh
seq 3 | x line wrap "[" "]"
```

各行を printf 形式のパターンでフォーマットする。

```sh
seq 3 | x line prf "item_%s\n"
```

各引数を新しい行に出力する。

```sh
x line prln a b c
```

行を2つずつグループ化する（出力: pair 1 2, pair 3 4, pair 5 6）。

```sh
seq 6 | x line args -n 2 'echo pair $1 $2'
```

パターンに一致する行をフィルタリングする。

```sh
seq 10 | x line minus 3 5 7
```

コロン区切りの文字列を行に分解する。

```sh
x line from "$PATH"
```

任意の区切り文字で文字列を分割する。

```sh
x line split ";" "a;b;c"
```

最初の一致箇所の行番号を調べる。

```sh
x line indexof pattern file.txt
```

ファイルの行数を数える。

```sh
x line count LICENSE .gitignore
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x line uni](/ja/mod/line/uni.md) | 標準入力の行を重複排除し、各行の最初の出現のみを出力する。O(1) の検索のための集合を使うため、`sort | uniq` より速い。 |
| [x line duo](/ja/mod/line/duo.md) | 標準入力から重複した行を見つけて出力し、2 回目に出現した順序を保つ。特定のフィールドをチェックする `-f field` と、カスタムフィールド区切りの `-s separator` に対応する。 |
| [x line uno](/ja/mod/line/uno.md) | 標準入力から重複のない行を見つけて出力し、最初の出現順を保つ。 |
| [x line join](/ja/mod/line/join.md) | 標準入力のすべての行を指定した区切り文字で結合する。`--noblank` で空行をスキップでき、任意の `begin`/`end` で各要素を囲むことができる。 |
| [x line wrap](/ja/mod/line/wrap.md) | 標準入力の各行に接頭辞と接尾辞を付ける。 |
| [x line count](/ja/mod/line/count.md) | 標準入力またはファイルの行数を数える。`wc -l` と同じだが数値のみ出力する。 |
| [x line prf](/ja/mod/line/prf.md) | printf 形式の書式文字列を使って標準入力の各行を整形して出力する。 |
| [x line prln](/ja/mod/line/prln.md) | 引数を1行ずつ出力する。 |
| [x line minus](/ja/mod/line/minus.md) | 標準入力の行をフィルタリングし、指定したパターンに一致する行を取り除く。 |
| [x line args](/ja/mod/line/args.md) | 標準入力の行を n 行ずつのバッチにまとめ、各バッチをシェル関数で処理する。 |
| [x line arg1](/ja/mod/line/arg1.md) | 標準入力の各行を1行ずつ $1 としてシェル関数に渡す。 |
| [x line from](/ja/mod/line/from.md) | 区切り文字で区切られた文字列を解析し、各要素を新しい行に出力する。区切り文字としてコロン、カンマ、スペースを自動判別する。 |
| [x line fromcomma](/ja/mod/line/fromcomma.md) | カンマ区切りの文字列をパースし、各要素を1行ずつ出力する。 |
| [x line fromcolon](/ja/mod/line/fromcolon.md) | コロン区切りの文字列をパースし、各要素を1行ずつ出力する。 |
| [x line fromeq](/ja/mod/line/fromeq.md) | 等号区切りの文字列をパースし、各要素を1行ずつ出力する。環境変数のような `key=value` ペアの解析に便利。 |
| [x line split](/ja/mod/line/split.md) | 指定した区切り文字で文字列を分割し、各要素を1行ずつ出力する。 |
| [x line indexof](/ja/mod/line/indexof.md) | ファイルまたは標準入力内で対象文字列を含む最初の行の行番号を探す。 |
| [x line contain](/ja/mod/line/contain.md) | ファイルまたは標準入力が対象文字列を含むか確認し、見つかれば 0 を返す。 |

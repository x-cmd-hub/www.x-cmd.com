---
url: /ja/mod/line/arg1.md
---
# x line arg1

標準入力の各行を1行ずつ $1 としてシェル関数に渡す。

## 使用例

各行に "item" を付ける（"item 1"、"item 2" などを出力）。

```sh
seq 5 | x line arg1 'echo item $1'
```

各行を処理して $1 の値を表示する。

```sh
printf "%s\n" a b c | x line arg1 'echo got $1'
```

## 使用方法

```sh
x line arg1
```
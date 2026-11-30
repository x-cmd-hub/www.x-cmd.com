---
url: /ja/mod/line/prf.md
---
# x line prf

printf 形式の書式文字列を使って標準入力の各行を整形して出力する。

## 使用例

各行に "item_" を付ける。

```sh
seq 3 | x line prf "item_%s\n"
```

カスタムパターンで各行を整形する。

```sh
seq 10 10 30 | x line prf "%d -> %d\n"
```

## 使用方法

```sh
x line prf
```
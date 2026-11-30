---
url: /ja/mod/line/uni.md
---
# x line uni

標準入力の行を重複排除し、各行の最初の出現のみを出力する。O(1) の検索のための集合を使うため、`sort | uniq` より速い。

## 使用例

2つの数値リスト (1, 2, 3 と 3, 2, 1) の重複を取り除き、唯一の並び 1, 2, 3 を出力する。

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

/bin と /usr/bin のすべてのコマンドを表示し、各コマンドは一度だけ列挙する。

```sh
{ ls /bin /usr/bin; } | x line uni
```

## 使用方法

```sh
x line uni
```
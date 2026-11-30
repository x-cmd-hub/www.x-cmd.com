---
url: /ja/mod/line/join.md
---
# x line join

標準入力のすべての行を指定した区切り文字で結合する。`--noblank` で空行をスキップでき、任意の `begin`/`end` で各要素を囲むことができる。


::: tip
スクリプト: `join_`
:::


## 使用例

各行をカンマとスペースで結合する。

```sh
echo -e "a\nb\nc" | x line join ", "
```

各行をパイプ文字で結合する。

```sh
seq 3 | x line join " | "
```

空行をスキップしながら各行を結合する。

```sh
echo -e "a\n\nb" | x line join --noblank ", "
```

## 使用方法

```sh
x line join
```
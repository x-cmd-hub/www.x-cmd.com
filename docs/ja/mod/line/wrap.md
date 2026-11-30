---
url: /ja/mod/line/wrap.md
---
# x line wrap

標準入力の各行に接頭辞と接尾辞を付ける。


::: tip
スクリプト: `wrap_`
:::


## 使用例

各行を角括弧で囲む。

```sh
seq 3 | x line wrap "[" "]"
```

各行を二重引用符で囲む。

```sh
seq 3 | x line wrap "\"" "\""
```

## 使用方法

```sh
x line wrap
```
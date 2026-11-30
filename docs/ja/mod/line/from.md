---
url: /ja/mod/line/from.md
---
# x line from

区切り文字で区切られた文字列を解析し、各要素を新しい行に出力する。区切り文字としてコロン、カンマ、スペースを自動判別する。


::: tip
スクリプト: `from_`
:::


## 使用例

コロン区切りの文字列をパースする。

```sh
x line from "a:b:c"
```

カンマ区切りの文字列をパースする。

```sh
x line from "a,b,c"
```

## 使用方法

```sh
x line from
```
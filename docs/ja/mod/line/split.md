---
url: /ja/mod/line/split.md
---
# x line split

指定した区切り文字で文字列を分割し、各要素を1行ずつ出力する。


::: tip
スクリプト: `split_`
:::


## 使用例

セミコロン区切りの文字列を分割する。

```sh
x line split ";" "a;b;c"
```

複数文字の区切り文字で分割する。

```sh
x line split "::" "one::two::three"
```

## 使用方法

```sh
x line split
```
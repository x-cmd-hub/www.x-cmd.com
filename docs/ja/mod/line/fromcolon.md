---
url: /ja/mod/line/fromcolon.md
---
# x line fromcolon

コロン区切りの文字列をパースし、各要素を1行ずつ出力する。


::: tip
スクリプト: `fromcolon_`
:::


## 使用例

コロン区切りの値をパースし、1行ずつ出力する。

```sh
x line fromcolon "a:b:c:d"
```

PATH 環境変数をパースする。

```sh
x line fromcolon "$PATH"
```

## 使用方法

```sh
x line fromcolon
```
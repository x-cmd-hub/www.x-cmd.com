---
url: /ja/mod/line/fromcomma.md
---
# x line fromcomma

カンマ区切りの文字列をパースし、各要素を1行ずつ出力する。


::: tip
スクリプト: `fromcomma_`
:::


## 使用例

カンマ区切りの値をパースし、1行ずつ出力する。

```sh
x line fromcomma "a,b,c,d"
```

カンマ区切りのパスリストをパースする。

```sh
x line fromcomma "/usr/bin,/usr/local/bin,/bin"
```

## 使用方法

```sh
x line fromcomma
```
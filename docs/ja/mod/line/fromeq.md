---
url: /ja/mod/line/fromeq.md
---
# x line fromeq

等号区切りの文字列をパースし、各要素を1行ずつ出力する。環境変数のような `key=value` ペアの解析に便利。


::: tip
スクリプト: `fromeq_`
:::


## 使用例

等号区切りの文字列をパースし、各要素を1行ずつ出力する。

```sh
x line fromeq "a=b=c"
```

環境変数をパースする（例: HOME=/home/user）。

```sh
x line fromeq "$HOME"
```

## 使用方法

```sh
x line fromeq
```
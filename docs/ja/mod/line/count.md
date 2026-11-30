---
url: /ja/mod/line/count.md
---
# x line count

標準入力またはファイルの行数を数える。`wc -l` と同じだが数値のみ出力する。


::: tip
スクリプト: `count_`
:::


## 使用例

複数のファイルの行数を数える（合計を出力する）。

```sh
x line count LICENSE .gitignore
```

標準入力の行数を数える。

```sh
x line count <LICENSE
```

## 使用方法

```sh
x line count
```
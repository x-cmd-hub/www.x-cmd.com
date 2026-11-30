---
url: /ja/mod/line/indexof.md
---
# x line indexof

ファイルまたは標準入力内で対象文字列を含む最初の行の行番号を探す。


::: tip
スクリプト: `indexof_`（`--awk`/`--sh` モード対応）
:::


## 使用例

標準入力から "hello" の行番号を探す。

```sh
x line indexof hello <<EOF hello world this is a test EOF
```

ファイル内で "pattern" の行番号を探す。

```sh
x line indexof pattern /path/to/file
```

## 使用方法

```sh
x line indexof
```
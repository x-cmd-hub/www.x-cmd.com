---
url: /ja/mod/line/contain.md
---
# x line contain

ファイルまたは標準入力が対象文字列を含むか確認し、見つかれば 0 を返す。

## 使用例

ファイルに "pattern" が含まれるか確認し、あれば "found" を出力する。

```sh
x line contain pattern /path/to/file && echo "found"
```

## 使用方法

```sh
x line contain
```
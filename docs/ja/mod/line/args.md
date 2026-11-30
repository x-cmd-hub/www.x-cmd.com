---
url: /ja/mod/line/args.md
---
# x line args

標準入力の行を n 行ずつのバッチにまとめ、各バッチをシェル関数で処理する。

## 使用例

2行ごとにグループ化し、"group 1 2"、"group 3 4"、"group 5 6" を出力する。

```sh
seq 6 | x line args -n 2 'echo group $1 $2'
```

3行ごとにグループ化し、"batch 1 2 3"、"batch 4 5 6"、"batch 7 8 9" を出力する。

```sh
seq 9 | x line args -n 3 'echo batch $1 $2 $3'
```

## 使用方法

```sh
x line args
```
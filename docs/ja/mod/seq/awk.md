---
url: /ja/mod/seq/awk.md
---
# x seq awk

`x seq awk <range> '<awk-body>'` を使うと awk のプログラム全体を実行できます。繰り返しは awk 内部が制御します。awk の本体では `iter(e)` 関数の本体を定義してください（既定は `{ print e; }`）。開始処理と後処理のために BEGIN/END ブロックも含められます。

## 使用例

完全な awk モードで 2, 4, 6, 8, 10 を出力する。

```sh
x seq awk 1:5 '{ print e * 2; }'
```

1 から 5 までの合計を計算し、結果を出力する。

```sh
x seq awk 1:5 '{ sum += e } END { print "sum =", sum }'
```

## 使用方法

```sh
x seq awk
```
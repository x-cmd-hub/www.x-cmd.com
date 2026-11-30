---
url: /ja/mod/line/minus.md
---
# x line minus

標準入力の行をフィルタリングし、指定したパターンに一致する行を取り除く。

## 使用例

1 から 5 のシーケンスから '2' を含む行を取り除く。

```sh
seq 5 | x line minus 2
```

シーケンスから複数の行（3, 5, 7）を取り除く。

```sh
seq 10 | x line minus 3 5 7
```

## 使用方法

```sh
x line minus
```
---
url: /ja/mod/line/duo.md
---
# x line duo

標準入力から重複した行を見つけて出力し、2 回目に出現した順序を保つ。特定のフィールドをチェックする `-f field` と、カスタムフィールド区切りの `-s separator` に対応する。

## 使用例

2つのリスト (1,2,3 と 5,4,3) を処理し、2 回目の出現で重複 (3) を出力する。

```sh
{ seq 1 3; seq 5 -1 3; } | x line duo
```

/bin と /usr/bin で複数回現れるコマンドを表示する。

```sh
{ ls /bin /usr/bin; } | x line duo
```

## 使用方法

```sh
x line duo
```
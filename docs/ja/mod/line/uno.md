---
url: /ja/mod/line/uno.md
---
# x line uno

標準入力から重複のない行を見つけて出力し、最初の出現順を保つ。

## 使用例

2つの数値リストと追加の1行を処理し、1回しか現れない行を出力する。

```sh
{ seq 1 3; seq 1 3; echo 2; } | x line uno
```

/bin または /usr/bin のどちらか一方に一度だけ現れるコマンドを表示する。

```sh
{ ls /bin /usr/bin; } | x line uno
```

## 使用方法

```sh
x line uno
```
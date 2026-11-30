---
url: /ja/mod/str/slice.md
---
# x str slice

部分文字列を取り出す（インデックスは0始まり）。2つのスタイル：
- slice: Pythonスタイル、開始:終了をコロンで区切る（例: 1:3、0:-1）。負のインデックスは末尾から数える
- substr: Cスタイル、開始位置と長さを指定（例: substr str 2 3）

## 使用方法

```sh
x str slice|substr
```
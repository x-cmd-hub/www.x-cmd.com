---
url: /ja/mod/path.md
---
# x path

PATH 変数を管理するコマンドラインツール

## 使用例

例: 対話型 app を使って PATH のディレクトリを表示する

```sh
x path
```

例: PATH の先頭にディレクトリを追加する

```sh
x path unshift /usr/bin
```

例: PATH の末尾にディレクトリを追加する

```sh
x path push /usr/local/bin
```

例: PATH から重複したディレクトリを削除する

```sh
x path uniq
```

例: PATH から /bin ディレクトリを削除する

```sh
x path rm /bin
```

例: PATH から最後のディレクトリを削除する

```sh
x path pop
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x path ls](/ja/mod/path/ls.md) | PATH 変数によって追加されたディレクトリを一覧表示する |
| [x path unshift](/ja/mod/path/unshift.md) | PATH 変数の先頭に新しいディレクトリを追加する |
| [x path push](/ja/mod/path/push.md) | PATH 変数の末尾に新しいディレクトリを追加する |
| [x path uniq](/ja/mod/path/uniq.md) | PATH 変数内の重複したディレクトリを削除する |
| [x path pop](/ja/mod/path/pop.md) | PATH 変数の最後のディレクトリを削除する |
| [x path rm](/ja/mod/path/rm.md) | PATH 変数によって追加されたディレクトリを削除する |

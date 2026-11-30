---
url: /ja/mod/pandoc.md
---
# x pandoc

pandoc はオープンソースのドキュメント変換ツールで、Markdown、HTML、PDF などさまざまな形式間でファイルを変換できます。

このモジュールはまず現在の環境にある pandoc コマンドを使用します。見つからない場合は、pandoc を自動的にダウンロードして使用できるよう手助けします。

## 使用例

Markdown ファイルを HTML ファイルに変換する

```sh
x pandoc -s input.md -o output.html
```

ウェブページを Markdown に変換する

```sh
x pandoc -s -r html http://www.gnu.org/software/make -o test.md
```

サポートされているすべての入力形式を一覧表示する

```sh
x pandoc --list-input-formats
```

`pandoc --help` コマンドと同等

```sh
x pandoc -- -help
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x pandoc --](/ja/mod/pandoc/--.md) | 'pandoc' コマンドを直接実行する |

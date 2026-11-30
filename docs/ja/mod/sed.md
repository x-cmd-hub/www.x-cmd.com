---
url: /ja/mod/sed.md
---
# x sed

sed (Stream Editor) は、大量のテキストをストリーム形式で処理できる強力なテキスト処理ツールです。ファイル内容の検索、置換、挿入、削除などの操作に適しています。

このモジュールは主に fzf を利用してテキスト内容の変更を対話的にプレビューし、式の変更による効果を動的に確認し、テキスト内容の中の文脈的な差分を表示できるようにしています。

fzf のプレビューウィンドウでは、ショートカットキー `ctrl-s` を使って diff を利用し、テキスト内容内のコンテキスト差分を確認できます。

## 使用例

例: 式によるテキストの検索・置換の効果対話的に確認する

```sh
x sed <test.txt
```

例: fzf を使って test.txt ファイルの変更をプレビューする

```sh
x sed --fzfapp test.txt
```

例: 'world' を 'universe' に置き換える

```sh
echo "hello world" | x sed 's/world/universe/'
```

例: ファイル内のすべての 'foo' を 'bar' にグローバル置換する

```sh
x sed 's/foo/bar/g' file.txt
```

例: ファイルの 2 行目から 5 行目を出力する

```sh
x sed -n '2,5p' file.txt
```

例: pattern を含む行を削除する

```sh
x sed '/pattern/d' file.txt
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x sed --fzfapp](/ja/mod/sed/--fzfapp.md) | fzf を使って sed にインタラクティブな APP を提供する |
| [x sed --cmd](/ja/mod/sed/--cmd.md) | sed コマンドを直接実行する |

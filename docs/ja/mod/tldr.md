---
url: /ja/mod/tldr.md
---
# x tldr

コンテンツは [tldr-pages](https://github.com/tldr-pages/tldr) プロジェクトに由来します。ヘルプドキュメントとは異なります。本モジュールが提供する内容は、コマンドで最もよく使われる使用例（使い方）と説明です。


::: tip
NO_COLOR、___X_CMD_TLDR_NO_BACKGROUND、___X_CMD_TLDR_ENABLE_COLOR 変数は tldr ドキュメントの表示に影響します
:::

::: tip fzf アプリは次の機能ショートカットに対応しています:
`ctrl-w`: プレビューウィンドウの折り返し表示を切り替える

`ctrl-R`: プレビューウィンドウのレイアウトを変更する
:::


## 使用例

例: git コマンドの一般的な使い方を表示する

```sh
x tldr git
```

例: git checkout サブコマンドの使い方を表示する

```sh
x tldr git checkout
```

例: fzf を使ってすべての TLDR ドキュメントを対話的に閲覧する

```sh
x tldr --fz
```

例: tlfz ショートカットを使って fzf ブラウザを起動する

```sh
x tlfz
```

例: 優先する言語を簡体字中国語に設定する。以後 'x tldr git' は中国語で表示されます

```sh
x tldr --lang zh
```

例: python の TLDR 内容を直接表示する

```sh
x tldr --cat python
```

例: tar コマンドのドキュメントのファイルパスを表示する

```sh
x tldr --which tar
```

例: TLDR ドキュメントのリソースを更新する

```sh
x tldr --update
```

## 使用方法

```sh
x tldr [FLAGS] [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | コマンド名 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--help`, `-h` | ヘルプを表示する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tldr --version](/ja/mod/tldr/--version.md) | tldr の現在のバージョンを表示する |
| [x tldr --update](/ja/mod/tldr/--update.md) | tldr のリソースファイルを更新する |
| [x tldr --ls](/ja/mod/tldr/--ls.md) | すべての利用可能なコマンドとコード例を一覧表示する |
| [x tldr --lang](/ja/mod/tldr/--lang.md) | 優先する言語を設定するか、言語の候補を表示する（既定は英語） |
| [x tldr --which](/ja/mod/tldr/--which.md) | コマンドに対応する tldr ドキュメントのパスを表示する |
| [x tldr --cat](/ja/mod/tldr/--cat.md) | コマンドまたはプログラミング言語のコード例の tldr ドキュメントを表示する |
| [x tldr --app](/ja/mod/tldr/--app.md) | app を使ってコマンドの tldr ドキュメントを表示する |
| [x tldr --fz](/ja/mod/tldr/--fz.md) | fzf を使って TLDR ページを検索・表示する |

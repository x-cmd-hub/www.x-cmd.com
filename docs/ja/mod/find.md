---
url: /ja/mod/find.md
---
# x find

ネイティブ find 式と 100 % 互換で、ノイズディレクトリを自動除外して検索を高速化します。デフォルトで隠しディレクトリ、node_modules、__pycache__ を除外します。検索ルートが $HOME のときは、権限ダイアログを避けるためプラットフォームディレクトリを自動除外します。


::: tip
注意！3つの観点で prune を管理します：(1) 隠しディレクトリ——主要なノイズ源。 .* を一括で除外し、--unhide で特定ディレクトリを解除できます；(2) 非隠しディレクトリ、デフォルトでは node_modules と __pycache__ のみ除外し、--prune で追加できます；(3) 検索ルートが $HOME の場合、権限ダイアログを避けるためプラットフォームディレクトリ（macOS: Applications/Library など）を自動除外します。--no-homeprune で無効化できます。
:::

::: tip
--prune と --unhide は : による複数値の区切りに対応しています。--prune vendor:venv は --prune vendor --prune venv と同じ意味です。
:::

::: tip
git プロジェクトでは、インデックス検索の 빠른 git ls-files と git grep の使用を推奨します。システム全体を検索する場合は、mdfind (macOS) または locate (Linux) を使用してください。
:::

::: tip
BFS（幅優先）検索には x bfind を使用してください。同じ除外ルールを共有し、結果は深さ順に並びます（浅い順が先）。デフォルトの深さは 3 で、-d で調整できます。
:::

::: tip
原理：find ROOT ! \( [隠しディレクトリ制御] -prune -o &lt;除外項目1&gt; -prune -o &lt;除外項目2&gt; -prune ... \) [ユーザー式]。3つの観点は思考モデルです。--prune は隠しディレクトリを含む任意のディレクトリ名を受け付け、独立した除外条件を生成します。--unhide と --prune が同じ隠しディレクトリを指す場合でも、そのディレクトリは除外されます。
:::


## 使用例

.ts ファイルを検索する(隠しディレクトリとノイズは自動除外)

```sh
x find . -name "*.ts"
```

.vscode と .claude を残し、json を探す

```sh
x find --unhide .vscode:.claude -- . -name "*.json"
```

build と release を除外リストに追加する

```sh
x find --prune build:release -- . -name "*.go"
```

HOME 内で json を探し、HOME の除外を無効にする

```sh
x find --no-homeprune ~ -name "*.json"
```

prune リストをリセットし、build と release を除外する

```sh
x find --reset-prune --prune release:build -- . -name "*.log"
```

3つの観点すべてを無効にした状態。生の find と同じです

```sh
x find --unhide-all --reset-prune --no-homeprune -- . -name "*.ts"
```

## 使用方法

```sh
x find
```
---
url: /ja/mod/githook.md
---
# x githook

Git フックの管理
## はじめに



YAML の宣言的な設定ファイルで、プロジェクトの Git Hooks を扱います。



Git Hooks: git の操作のときに起動するカスタムスクリプトを指します。たとえばコミットの前にコードスタイルやデータ形式などを検査するスクリプトです。



[gitconfig](/ja/mod/gitconfig.md) モジュールを開発する中で、言語ごとに Git Hooks の管理方法が違うことに気づきました。たとえば Node には husky、Python には pre-commit があり、これらのツールは言語ランタイムに依存することが多く、設定の方法や使い方もさまざまです。



この背景のもと、Git Hooks の管理を gitconfig モジュールから切り出して githook モジュールを作りました。このモジュールは Git Hooks をより普遍的で便利な方法で扱うことを目指しており、依存パッケージを追加でダウンロードすることなく、導入してすぐ使える Git Hooks 管理ツールです。



## 使い方


1. プロジェクトのルートに `.x-cmd/git/hook.yml` という宣言的な設定ファイルを作ります。
2. 設定ファイルに Git Hooks のコマンドを書きます。例:
```yml
pre-commit: echo "pre-commit"
post-commit: |
  echo "post-commit-1"
  echo "post-commit-2"
```
3. 変更を反映させるコマンドを実行します: `x githook apply`



## 設定の自動 `apply`



プロジェクトで最初に `x githook apply` または `x gitconfig apply` を実行して設定を反映させたあと、hook の設定を変更すると、hook を起動する前に設定ファイルの更新時刻を比較して、hook の設定が自動的に更新されます。



:::info

hook の起動と実行の効率を考えるため、hook が動く環境では x-cmd を読み込みません。



hook の環境で `x` を使いたい場合は、次の方法で読み込めます:
```yml
pre-commit: |
  . "$HOME/.x-cmd.root/X"
  x cowsay "pre-commit"
```

:::



## リポジトリを clone したあとの設定



`x git clone`、`x gh cl`、`x gt cl` など x-cmd の一連の git CLI でプロジェクトを clone すると、設定を反映するための `apply` が自動的に 1 度走ります。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x githook apply](/ja/mod/githook/apply.md) | yml 設定ファイルを適用する |
| [x githook clear](/ja/mod/githook/clear.md) | フックファイルを削除し、設定を取り消す |

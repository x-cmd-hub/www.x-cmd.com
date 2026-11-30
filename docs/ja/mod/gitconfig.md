---
url: /ja/mod/gitconfig.md
---
# x gitconfig

Git 設定の管理
## はじめに



宣言的な YAML ファイルでプロジェクトの git config を扱います。プロジェクトの `.git/config` をそのまま管理できる、導入してすぐ使えるソリューションです。



## 使い方


1. プロジェクトのルートに `.x-cmd/git/config.yml` という宣言的な設定ファイルを作ります。
2. git の設定を書きます。設定の書き方は 2 通り用意しており、コード例は次の通りです。
```yml
# 1. `.` で階層関係を表します。
core.editor: vim
# 2. 入れ子のオブジェクトを使います。
core:
  editor: vim
```
3. 変更を反映させるコマンドを実行します: `x gitconfig apply`



## theme モジュールと組み合わせて変更を通知する



[theme](/ja/mod/theme.md) モジュールは、プロジェクトディレクトリ内の設定ファイルの更新時刻を比較します。コマンドプロンプトに変更通知を差し込み、必要に応じて設定を反映するよう促します。


```ansi
[90mGit configure modified. Run `x gitconfig apply`[0m
[35m~/project[0m [34m(main)[0m [32m$[0m
```



## リポジトリを clone したあとの設定



`x git clone`、`x gh cl`、`x gt cl` など x-cmd の一連の git CLI でプロジェクトを clone すると、設定を反映するための `apply` が自動的に 1 度走ります。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gitconfig apply](/ja/mod/gitconfig/apply.md) | git 設定の yml を適用する |

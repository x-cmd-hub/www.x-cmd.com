---
url: /ja/mod/elv.md
---
# x elv

elvish は Go で書かれた新しいシェルで、コマンドラインでの複雑なデータ操作やインタラクションを行いたいユーザーに最適です。

このモジュールは主に elvish 上で x-cmd ツールセットを呼び出すサポートを提供しさらに公式サイト（ elv.sh ）の検索、インストールなしでの使用、LLM による elvish コマンドの生成といった機能を追加します。

## 使用例

x-cmd ツールセット（x コマンド、c コマンド、@gpt、カンマコマンドなど）を elvish 環境に導入する。

```sh
x elv --setup
```

elv.sh のウェブサイトで "alias" に関するコンテンツを検索し、結果をインタラクティブなテーブル形式で表示する。

```sh
x elv : alias
```

elvish を起動する。ローカルに elvish が未インストールの場合は、自動的に x-cmd pkg 経由でインストールして使用する（この過程で環境変数や依存関係には影響しません）。

```sh
x elv
```

## 使用方法

```sh
x elv [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `elvish` のサブコマンドまたはオプションを拡張する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x elv setup](#x-elv-setup) | elvish 環境に x-cmd ツールセットを導入する。既定値は all。 |
| [x elv ddgo](#x-elv-ddgo) | elv.sh のウェブサイトで指定された内容を検索する |


### x elv setup

elvish 環境に x-cmd ツールセットを導入する。既定値は all。


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x elv setup all](#x-elv-setup-all) | （既定）ワンクリックで x-cmd ツールセットを elvish 環境に導入する（lib ディレクトリの a.elv と x.elv を導入し）、$HOME/.config/elvish/rc.elv を変更して x-cmd ツールセットを導入する。 |
| [x elv setup mod](#x-elv-setup-mod) | x-cmd の拡張モジュールのみを elvish 環境に導入する（lib ディレクトリの a.elv と x.elv を導入）が、rc.elv には自動的に導入しない（lib ディレクトリの a.elv と x.elv のみを導入）。 |
| [x elv setup rc](#x-elv-setup-rc) | x-cmd ツールセットを導入するためだけに $HOME/.config/elvish/rc.elv ファイルを変更する（lib ディレクトリの a.elv と x.elv の 2 つのファイルは自動的に導入されない）。 |


### x elv setup all

（既定）ワンクリックで x-cmd ツールセットを elvish 環境に導入する（lib ディレクトリの a.elv と x.elv を導入し）、$HOME/.config/elvish/rc.elv を変更して x-cmd ツールセットを導入する。


- **使用方法**:

```sh
x elv setup|--setup all
```

### x elv setup mod

x-cmd の拡張モジュールのみを elvish 環境に導入する（lib ディレクトリの a.elv と x.elv を導入）が、rc.elv には自動的に導入しない（lib ディレクトリの a.elv と x.elv のみを導入）。


- **使用方法**:

```sh
x elv setup|--setup mod
```

### x elv setup rc

x-cmd ツールセットを導入するためだけに $HOME/.config/elvish/rc.elv ファイルを変更する（lib ディレクトリの a.elv と x.elv の 2 つのファイルは自動的に導入されない）。


- **使用方法**:

```sh
x elv setup|--setup rc
```

### x elv ddgo

elv.sh のウェブサイトで指定された内容を検索する


- **使用方法**:

```sh
x elv ddgo|: <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテンツ |

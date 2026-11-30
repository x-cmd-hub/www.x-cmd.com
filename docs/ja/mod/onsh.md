---
url: /ja/mod/onsh.md
---
# x onsh

xonsh は Python 取代のシェルであり、ユーザーがコマンドラインで Python のコマンドとシェルコマンドを混ぜて使えるようにします。

本モジュールは主に xonsh 上で x-cmd ツールセットを呼び出すためのサポートを提供し、公式サイト ( xon.sh ) の検索、インストール不要での利用、LLM による xonsh コマンドの生成などの機能を追加します。


::: tip xonsh では `@<name>` はアノテーションとして解釈されるため、引数 given がない場合 ( 例えば `@gemini` ) 、xonsh は関数がデコレートされるのを待ちます。
ユーザーは `;` を入力することでこの問題を回避できます。例: `@gemini ;`
:::


## 使用例

$HOME/.xonshrc ファイルを修正し、x-cmd ツールキット (x コマンド、c コマンド、@gpt、カンマコマンドなど) を xonsh 環境に導入する。

```sh
x onsh setup
```

xon.sh のサイトで "alias" に関するコンテンツを検索し、結果をインタラクティブな表形式で表示する

```sh
x onsh : alias
```

xonsh を起動します。ローカルに xonsh がまだインストールされていない場合は、x-cmd pkg システムを通じて自動的にインストールして使用します (この過程で環境変数や依存関係に影響は与えません)。

```sh
x onsh
```

## 使用方法

```sh
x onsh [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `xonsh` のサブコマンドまたはオプションを拡張します |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x onsh setup](#x-onsh-setup) | $HOME/.xonshrc ファイルを修正し、xonsh 環境に x-cmd ツールセットを導入する |
| [x onsh ddgo](#x-onsh-ddgo) | xon.sh のサイトで指定した内容を検索する |


### x onsh setup

$HOME/.xonshrc ファイルを修正し、xonsh 環境に x-cmd ツールセットを導入する


- **使用方法**:

```sh
x onsh setup|--setup
```

### x onsh ddgo

xon.sh のサイトで指定した内容を検索する


- **使用方法**:

```sh
x onsh ddgo|: <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテンツ |

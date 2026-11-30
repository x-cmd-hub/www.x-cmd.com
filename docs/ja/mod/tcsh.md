---
url: /ja/mod/tcsh.md
---
# x tcsh

tcsh は本质上、プログラム可能なコマンドライン補完、コマンドライン編集、およびいくつかのその他の機能を持つ C シェルです。

このモジュールは主に tcsh 上で x-cmd ツールセットを呼び出すためのサポートを提供し、@gpt や ChatGPT とのチャット、LLM による tcsh コマンドの生成などの機能を追加します。

## 使用例

$HOME/.tcshrc ファイルを変更して、x コマンド、c コマンド、@gpt、カンマコマンドなど x-cmd ツールキットを tcsh 環境に導入する。

```sh
x tcsh setup
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tcsh setup](#x-tcsh-setup) | x-cmd を tcsh 環境に導入する |


### x tcsh setup

x-cmd を tcsh 環境に導入する


- **使用方法**:

```sh
x tcsh setup|--setup
```
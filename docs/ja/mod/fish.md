---
url: /ja/mod/fish.md
---
# x fish

fish (Friendly Interactive Shell) は知的でユーザーフレンドリーなコマンドラインシェルです。

このモジュールは主に fish 上で x-cmd ツールセットを呼び出すためのサポートを提供し、公式サイト ( fishshell.com ) の検索、インストール不要での利用 (TODO)、LLM による fish コマンドの生成などの機能を追加します。

## 使用例

公式ウェブサイト fishshell.com で alias に関するコンテンツを検索し、検索結果を表示する

```sh
x fish : alias
```

$HOME/.config/fish/config.fish を変更して、x-cmd ツールセットを fish 環境に導入する ; 完了後、fish で x-cmd ツールセット（x コマンド、c コマンド、@gpt、カンマコマンドなど）を使用できます

```sh
x fish setup
```

## 使用方法

```sh
x fish [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `fish` のサブコマンドまたはオプションを拡張する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x fish setup](#x-fish-setup) | fish 環境に x-cmd を注入する |
| [x fish ddgo](#x-fish-ddgo) | fishshell.com のウェブサイトで関連情報を検索する |


### x fish setup

fish 環境に x-cmd を注入する


- **使用方法**:

```sh
x fish setup|--setup
```

### x fish ddgo

fishshell.com のウェブサイトで関連情報を検索する


- **使用方法**:

```sh
x fish ddgo|: <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 内容 |

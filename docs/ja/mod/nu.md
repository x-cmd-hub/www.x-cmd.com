---
url: /ja/mod/nu.md
---
# x nu

nushell は Rust をベースとしたシェルで、よりモダンなユーザーインターフェースを提供し、強力なデータ処理機能をサポートしています。

このモジュールは主に nushell 上で x-cmd ツールセットを呼び出すためのサポートを提供し、公式サイト ( nushell.sh ) の検索、インストール不要での利用、LLM による nushell コマンドの生成などの機能を追加します。

## 使用例

'env.nu' ファイルを変更して、x-cmd ツールセット（x コマンド、c コマンド、@gpt、カンマコマンドなど）を nushell 環境に導入します。

```sh
x nu --setup
```

nushell.sh ウェブサイトで "alias" に関する内容を検索し、検索結果をインタラクティブなテーブル形式で表示します。

```sh
x nu : alias
```

nushell を起動します。nushell がローカルにまだインストールされていない場合は、x-cmd pkg システムを通じて自動的にインストールして使用します（このプロセスはお使いの環境変数や依存関係に影響しません）。

```sh
x nu
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x nu setup](#x-nu-setup) | nushell 環境に x-cmd を注入する |
| [x nu ddgo](#x-nu-ddgo) | DuckDuckGo を使用して nushell のウェブサイトで関連情報を検索する |


### x nu setup

nushell 環境に x-cmd を注入する


- **使用方法**:

```sh
x nu setup|--setup
```

### x nu ddgo

DuckDuckGo を使用して nushell のウェブサイトで関連情報を検索する


- **使用方法**:

```sh
x nu ddgo|: <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 内容 |

---
url: /ja/mod/pixi.md
---
# x pixi

Pixi は conda エコシステムを基盤としたクロスプラットフォームで多言語対応のパッケージマネージャーおよびワークフローツールです。公式サイトは https://prefix.dev/ です。

このモジュールはまず現在の環境で利用可能な PixiJS があればそれを使用します。見つからない場合は自動的に `x pixi --install` を実行してインストールと有効化を行います。

このモジュールの主な目的は、Pixi のインストールと利用におけるユーザー体験を最適化することです。例えば、中国のユーザー向けに Codeberg の Pixi ミラーを使うことでダウンロード速度を向上させます。

さらに、インストール可能な Pixi パッケージを対話的に検索・プレビューできる `la` コマンド，以及 `use` や `unuse` のような x-cmd スタイルのコマンドを提供し、現在のユーザー環境内のグローバルパッケージを管理できます。

## 使用例

ユーザー環境に fish シェルと jq をインストールする。`pixi global install fish jq` と同等。

```sh
x pixi use fish jq
```

ユーザー環境内のパッケージと依存関係を一覧表示する。

```sh
x pixi use ls
```

対話型アプリを使って利用可能なすべてのパッケージを検索する

```sh
x pixi
```

pixi を使って yq コマンドをグローバルにインストールする

```sh
x pixi g install yq
```

現在のユーザー環境で pixi を有効化する。

```sh
x pixi --activate
```

現在のユーザー環境で pixi を有効化する。

```sh
x pixi --deactivate
```

pixi をインストールする（デフォルトで最新バージョン）

```sh
x pixi --upgrade
```

pixi をインストールする（デフォルトで最新バージョン）

```sh
x pixi --install
```
## はじめに



`x pixi` モジュールは、x-cmd チームが posix shell で実装した pixi コマンドの拡張ツールです。pixi コマンドのインストールと利用体験を、次のように改善します:
1. advise の自動補完機能を提供します。中国語圏のユーザーには advise のローカライズ版も提供しています。
2. 中国語圏のユーザーでは、GitHub へのアクセスでネットワークに問題が生じることがあるため、Codeberg のミラーを利用して pixi をすばやくダウンロード、インストールできるようにしています。
3. ドキュメント検索機能を提供します。コマンドラインから pixi.sh サイトのドキュメント内容を検索できるので、欲しい pixi コマンドのドキュメントをすぐに取得できます。
4. `la` コマンドを提供します。対話環境では `fzf` を対話フレームワークとして使い、必要なソフトウェアをすばやく見つけ、その情報を表示できます。



## prefix-dev/pixi



[`pixi`](https://github.com/prefix-dev/pixi) は、[prefix-dev チーム](https://github.com/prefix-dev) が Rust で開発した、パッケージとワークフローの管理ツールです。Python、Git、Vim、jq などのさまざまなソフトウェアツールをダウンロードしてインストールでき、プロジェクトの環境、依存関係、タスクなどを管理できます。



`pixi` は Conda エコシステムを土台としており、Conda と PyPI の両方のエコシステムと互換性があります。Conda と比べて `pixi` は単一の実行ファイルにコンパイルされており、依存関係の解決とパッケージのインストールが速く、メモリ使用量も少なく、より充実したプロジェクト管理機能を備えています。軽量で効率的な解決を必要とする Conda ユーザーにはとても良い選択肢です。

## 使用方法

```sh
x pixi [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `pixi` のサブコマンドまたはオプションを拡張する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x pixi unuse](/ja/mod/pixi/unuse.md) | ユーザー環境でソフトウェアパッケージをアンインストールする。`x pixi use rm` または `pixi global uninstall` と同等。 |
| [x pixi use](/ja/mod/pixi/use.md) | ユーザー環境内のソフトウェアパッケージを管理します。デフォルトでは `x pixi use add <pkg> [pkg...]` または `pixi global install <pkg> [pkg...]` の実行と同等です。 |
| [x pixi --install](/ja/mod/pixi/--install.md) | 指定されたバージョンの pixi をインストールする |
| [x pixi --uninstall](/ja/mod/pixi/--uninstall.md) | pixi をアンインストールし、関連データ（HOME ディレクトリ内の .pixi ディレクトリ）を削除する。 |
| [x pixi --activate](/ja/mod/pixi/--activate.md) | pixi を有効化して、グローバルインストールしたソフトウェアを直接実行できるようにする |
| [x pixi --deactivate](/ja/mod/pixi/--deactivate.md) | pixi が無効になっている場合、新しく起動したシェルは PATH などの pixi の環境変数を自動的に読み込みません。そのため、pixi でグローバルにインストールしたソフトウェアは利用できなくなります。 |
| [x pixi --upgrade](/ja/mod/pixi/--upgrade.md) | pixi を最新バージョンに更新する。 |
| [x pixi la](/ja/mod/pixi/la.md) | pixi がサポートしているパッケージを一覧表示する |
| [x pixi ddgo](/ja/mod/pixi/ddgo.md) | 指定した内容を pixi.sh ウェブサイトで検索する |
| [x pixi --](/ja/mod/pixi/--.md) | pixi コマンドを直接実行する |

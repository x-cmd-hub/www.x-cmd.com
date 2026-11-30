---
url: /ja/mod/asdf.md
---
# x asdf

asdf は、Ruby、Node.js、Elixir、Erlang などのさまざまな開発言語環境やソフトウェアツールのインストールに対応した拡張可能なバージョンマネージャーです。


::: tip
asdf エコシステムは git コマンドに依存しています。環境に git がない場合、asdf で一部のソフトウェアをインストールするときに失敗することがあります。
:::

::: tip asdf モジュールは、Go で書き直された asdf（v0.16.0 以降）に対応しました。
以前の Bash ベースの実装（v0.15.0 以前など）と比べると、新しいバージョンでは内部構造が大きく変更されています。

順滑な移行のため、公式のアップグレードガイドを読むことを推奨します: https://asdf-vm.com/guide/upgrading-to-v0-16.html
:::


## 使用例

対話式 app を開いてソフトウェアを検索し、インストールに進む

```sh
x asdf
```

グローバル環境で Node.js をインストールして使用する

```sh
x asdf use nodejs
```

インストール済みの Node.js をアンインストールする

```sh
x asdf unuse nodejs
```

asdf を無効化し、asdf でインストールしたソフトウェアが直接実行できないようにする

```sh
x asdf --deactivate
```

## 使用方法

```sh
x asdf [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `asdf` のサブコマンドやオプションを拡張する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x asdf --install](/ja/mod/asdf/--install.md) | 指定されたバージョンの asdf をインストールする |
| [x asdf --uninstall](/ja/mod/asdf/--uninstall.md) | asdf をアンインストールし、関連データ（HOME ディレクトリ内の .asdf ディレクトリ）を削除する |
| [x asdf --activate](/ja/mod/asdf/--activate.md) | asdf を有効化して、グローバルインストール済みのソフトウェアをそのまま実行できるようにする |
| [x asdf --deactivate](/ja/mod/asdf/--deactivate.md) | asdf を無効化すると、新しく起動したシェルは PATH などの asdf の環境変数を自動的に読み込みません。これにより、asdf でグローバルインストールしたソフトウェアにはアクセスできなくなります。 |
| [x asdf --upgrade](/ja/mod/asdf/--upgrade.md) | Asdf を最新バージョンに更新する |
| [x asdf ls](/ja/mod/asdf/ls.md) | インストール済みソフトウェアを一覧表示する |
| [x asdf lr](/ja/mod/asdf/lr.md) | インストール可能なソフトウェアを一覧表示する |
| [x asdf use](/ja/mod/asdf/use.md) | 指定パッケージのプラグインをダウンロードし、指定バージョンをインストールしてグローバルバージョンに設定する。（拡張機能。plugin add + install + set --home に相当） |
| [x asdf unuse](/ja/mod/asdf/unuse.md) | 指定パッケージをアンインストールし、そのプラグインを削除する。（plugin remove に相当） |
| [x asdf ddgo](/ja/mod/asdf/ddgo.md) | DuckDuckGo を使用して公式 GitHub リポジトリからソフトウェア関連情報を検索する |
| [x asdf ddgoai](/ja/mod/asdf/ddgoai.md) | DuckDuckGo と AI モジュールを使用して asdf ソフトウェアの内容リストを要約する |
| [x asdf --](/ja/mod/asdf/--.md) | asdf コマンドを直接実行する |

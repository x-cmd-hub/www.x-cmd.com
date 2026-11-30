---
url: /ja/mod/pkgx.md
---
# x pkgx

pkgx は独立した軽量なユニバーサルツールランナーで、事先にインストールや設定をしなくても、開発者があらゆるオープンソースツールを直接取得して実行できます。

開発環境における「バージョン管理」と「即時の可用性」の問題を解決することを目的としており、公式サイトは https://pkgx.dev/ です。

## 使用例

対話型 APP ですべての利用可能なパッケージを検索する。`x pkgx ls` と同等

```sh
x pkgx
```

システムにインストール・登録せず、PATH も変更せずに bun ソフトウェアを使う

```sh
x pkgx bun --eval 'console.log("hello world")'
```

現在の実行環境に fzf を追加し、fzf コマンドを直接実行できるようにする

```sh
eval "$(x pkgx +fzf)"
```

'pkgx --help' コマンドと同等

```sh
x pkgx -- --help
```

## 使用方法

```sh
x pkgx [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `pkgx` のサブコマンドやオプションを拡張する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x pkgx --install](/ja/mod/pkgx/--install.md) | 指定したバージョンの pkgx をインストールする |
| [x pkgx --uninstall](/ja/mod/pkgx/--uninstall.md) | pkgx をアンインストールする |
| [x pkgx --activate](/ja/mod/pkgx/--activate.md) | pkgx を有効化する |
| [x pkgx --deactivate](/ja/mod/pkgx/--deactivate.md) | pkgx を無効化する |
| [x pkgx --upgrade](/ja/mod/pkgx/--upgrade.md) | pkgx を最新バージョンに更新する。 |
| [x pkgx ddgo](/ja/mod/pkgx/ddgo.md) | docs.pkgx.sh のウェブサイトで指定した内容を検索する |
| [x pkgx ls](/ja/mod/pkgx/ls.md) | pkgx がサポートするパッケージを一覧表示する |
| [x pkgx --](/ja/mod/pkgx/--.md) | pkgx コマンドを直接実行する |

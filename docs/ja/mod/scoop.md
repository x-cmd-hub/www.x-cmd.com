---
url: /ja/mod/scoop.md
---
# x scoop

scoop をベースにした拡張モジュール。自動ダウンロード、効率的な検索、ミラーによる高速化、コマンド補完を提供し、シールとのシームレスな統合を実現します

## 使用例

インストール済みのソフトウェアを一覧表示する

```sh
x scoop ls/list
```

aria2 を有効にしてマルチスレッドでパッケージをダウンロードする

```sh
x scoop aria2 enable
```

Telegram の詳細情報を表示する

```sh
x scoop info telegram --verbose
```

ローカルキャッシュを使わず、リモートソースから最新の Telegram を再ダウンロードする

```sh
x scoop install telegram --no-cache
```

現在利用できる buckets を表示する

```sh
x scoop bucket list
```

既知の bucket を追加する

```sh
x scoop bucket add <bucket>
```

サードパーティの bucket を追加する

```sh
x scoop bucket add <name> <repo>
```

サードパーティの bucket からダウンロードする

```sh
x scoop install <bucket name>/<app_name>
```

ネイティブのプロキシコマンドを使う

```sh
x scoop config proxy 127.0.0.0:8888
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x scoop qs](/ja/mod/scoop/qs.md) | scoop-search を使って利用可能なアプリケーションをすばやく検索します |
| [x scoop aria2](/ja/mod/scoop/aria2.md) | aria2 を有効/無効にする |
| [x scoop config](/ja/mod/scoop/config.md) | 設定値の取得または設定 |
| [x scoop proxy](/ja/mod/scoop/proxy.md) | x-cmd proxy モジュールでプロキシを使用する |
| [x scoop mirror](/ja/mod/scoop/mirror.md) | Scoop が現在使用しているミラーを表示または変更する |
| [x scoop ls](/ja/mod/scoop/ls.md) | インストール済みアプリケーションを一覧表示する |
| [x scoop la](/ja/mod/scoop/la.md) | インストール可能なすべてのソフトウェアを一覧表示する |
| [x scoop ddgo](/ja/mod/scoop/ddgo.md) | DuckDuckGo で github.com/ScoopInstaller の関連情報を検索する |
| [x scoop ddgoai](/ja/mod/scoop/ddgoai.md) | DuckDuckGo と AI モジュールを使って github.com/ScoopInstaller の関連情報を要約・絞り込みする |
| [x scoop --](/ja/mod/scoop/--.md) | scoop のネイティブコマンドを実行する |

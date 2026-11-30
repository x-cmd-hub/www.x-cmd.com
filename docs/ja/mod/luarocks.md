---
url: /ja/mod/luarocks.md
---
# x luarocks

luarocks の拡張モジュール


::: tip
`x luarocks help` を実行すると、luarocks ネイティブコマンドのヘルプが得られます
:::


## 使用例

lua-cjson モジュールをインストールする

```sh
x luarocks i lua-cjson
```

lua-cjson モジュールをアンインストールする

```sh
x luarocks remove lua-cjson
```

luarocks.cn サーバーを使って https://luarocks.org へのアクセスを高速化する

```sh
x luarocks install lua-cjson --server https://luarocks.cn
```
## はじめに



`x luarocks` は luarocks コマンドを拡張したモジュールです。主な目的は luarocks のインストール設定を手軽にすることと、luarocks を使うときの体験を向上させることです。



## x luarocks モジュールが使う luarocks のバージョン



`x luarocks` は既定で、ユーザーが現在使っている luarocks を呼び出します。ユーザーの環境に luarocks がない場合、`x luarocks` モジュールは [x-cmd のパッケージシステムが提供する luarocks](https://x-cmd.com/pkg/luarocks) をインストールして呼び出します。そのバージョンは luarocks 3.11.0 です。



x-cmd のパッケージシステムが提供する luarocks は、既定で同じパッケージシステムが提供する lua 5.4.6 を使います。luarocks の該当設定を調整すれば、別の lua バージョンを選ぶこともできます。

**Windows プラットフォーム**では、x-cmd のパッケージシステムが提供する luarocks は LuaRocks 公式のプリコンパイル版です。

**Linux プラットフォーム**と **MacOS プラットフォーム**では、x-cmd のパッケージシステムが LuaRocks の公式ソースコードを取得し、[cosmo が提供する make](https://x-cmd.com/mod/cosmo) を使って luarocks をコンパイルしてインストールします。



## luarocks install 機能の依存関係（gcc、unzip など）の扱い



`x luarocks install` は既定で、ユーザーが現在使っている gcc、unzip などのツールを呼び出します。これらのツールがユーザーの環境にない場合は、`x lua ensurecc` + `x cosmo use unzip` を代替案として用意しています。この方法なら **root 権限** なしで環境をすばやく用意でき、**Windows プラットフォーム**、**Linux プラットフォーム**、**MacOS プラットフォーム** のいずれでも動作します。

`x lua ensurecc` と `x cosmo use unzip` の詳しい内容は [x-cmd mod](https://x-cmd.com/mod/) にあります。

## 使用方法

```sh
x luarocks [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `luarocks` のサブコマンドまたはオプションを拡張する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x luarocks open](#x-luarocks-open) | ブラウザで luarocks や Lua モジュールの情報を表示する |
| [x luarocks install](#x-luarocks-install) | Lua モジュールをインストールする |
| [x luarocks proxy](#x-luarocks-proxy) | luarocks が現在使用しているプロキシを表示または変更する |
| [x luarocks admin](#x-luarocks-admin) | luarocks-admin を使って LuaRocks リポジトリを管理する |
| [x luarocks help](#x-luarocks-help) | コマンドのヘルプを表示する。 |
| [x luarocks completion](#x-luarocks-completion) | シェルの補完スクリプトを出力する。 |
| [x luarocks build](#x-luarocks-build) | rock をビルド/コンパイルする。 |
| [x luarocks config](#x-luarocks-config) | LuaRocks の設定に関する情報を問い合わせる。 |
| [x luarocks doc](#x-luarocks-doc) | インストール済み rock のドキュメントを表示する。 |
| [x luarocks download](#x-luarocks-download) | rocks サーバーから特定の rock ファイルをダウンロードする。 |
| [x luarocks init](#x-luarocks-init) | LuaRocks を使用して Lua プロジェクト用のディレクトリを初期化する。 |
| [x luarocks lint](#x-luarocks-lint) | rockspec の構文をチェックする。 |
| [x luarocks list](#x-luarocks-list) | 現在インストールされている rock を一覧表示する。 |
| [x luarocks make](#x-luarocks-make) | rockspec を使用してカレントディレクトリのパッケージをコンパイルする。 |
| [x luarocks new_version](#x-luarocks-new-version) | rock の新バージョン用の rockspec を自動生成する。 |
| [x luarocks pack](#x-luarocks-pack) | ソースまたはバイナリをパッケージして rock を作成する。 |
| [x luarocks path](#x-luarocks-path) | 現在設定されているパッケージパスを返す。 |
| [x luarocks purge](#x-luarocks-purge) | ツリーからインストール済みの rock をすべて削除する。 |
| [x luarocks remove](#x-luarocks-remove) | rock をアンインストールする。 |
| [x luarocks search](#x-luarocks-search) | LuaRocks サーバーを問い合わせる。 |
| [x luarocks show](#x-luarocks-show) | インストール済み rock の情報を表示する。 |
| [x luarocks test](#x-luarocks-test) | カレントディレクトリでテストスイートを実行する。 |
| [x luarocks unpack](#x-luarocks-unpack) | rock の内容を解凍する。 |
| [x luarocks upload](#x-luarocks-upload) | rockspec を公開 rocks リポジトリにアップロードする。 |
| [x luarocks which](#x-luarocks-which) | 指定したモジュール名に対応するファイルを示す。 |
| [x luarocks write_rockspec](#x-luarocks-write-rockspec) | rockspec ファイルのテンプレートを書き出す。 |


### x luarocks open

ブラウザで luarocks や Lua モジュールの情報を表示する


- **使用方法**:

```sh
x luarocks open [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--home` | luarocks の公式ホームページを表示する |
| `--gh` | luarocks の GitHub リポジトリを表示する |
| `--search` | luarocks 内で Lua モジュールを検索する |


### x luarocks install

Lua モジュールをインストールする


- **使用方法**:

```sh
x luarocks install|i <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Lua モジュール |


### x luarocks proxy

luarocks が現在使用しているプロキシを表示または変更する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x luarocks proxy ls](#x-luarocks-proxy-ls) | luarocks が使用しているプロキシを一覧表示する |
| [x luarocks proxy use](#x-luarocks-proxy-use) | luarocks が使用するプロキシを設定する |
| [x luarocks proxy unuse](#x-luarocks-proxy-unuse) | luarocks が使用しているプロキシの設定を解除する |
| [x luarocks proxy try](#x-luarocks-proxy-try) | 現在の Shell でのみ有効なプロキシを設定する |
| [x luarocks proxy untry](#x-luarocks-proxy-untry) | 現在の Shell でのみ有効なプロキシの設定を解除する |


### x luarocks proxy ls

luarocks が使用しているプロキシを一覧表示する


- **使用方法**:

```sh
x luarocks proxy|--xproxy ls
```

### x luarocks proxy use

luarocks が使用するプロキシを設定する


- **使用方法**:

```sh
x luarocks proxy|--xproxy use
```

### x luarocks proxy unuse

luarocks が使用しているプロキシの設定を解除する


- **使用方法**:

```sh
x luarocks proxy|--xproxy unuse
```

### x luarocks proxy try

現在の Shell でのみ有効なプロキシを設定する


- **使用方法**:

```sh
x luarocks proxy|--xproxy try
```

### x luarocks proxy untry

現在の Shell でのみ有効なプロキシの設定を解除する


- **使用方法**:

```sh
x luarocks proxy|--xproxy untry
```

### x luarocks admin

luarocks-admin を使って LuaRocks リポジトリを管理する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x luarocks admin help](#x-luarocks-admin-help) | コマンドのヘルプを表示する。 |
| [x luarocks admin completion](#x-luarocks-admin-completion) | シェルの補完スクリプトを出力する。 |
| [x luarocks admin add](#x-luarocks-admin-add) | rock または rockspec を rocks サーバーに追加する。 |
| [x luarocks admin make_manifest](#x-luarocks-admin-make-manifest) | リポジトリのマニフェストファイルをコンパイルする。 |
| [x luarocks admin refresh_cache](#x-luarocks-admin-refresh-cache) | リモート rocks サーバーのローカルキャッシュを更新する。 |
| [x luarocks admin remove](#x-luarocks-admin-remove) | rock または rockspec を rocks サーバーから削除する。 |


### x luarocks admin help

コマンドのヘルプを表示する。


- **使用方法**:

```sh
x luarocks admin help
```

### x luarocks admin completion

シェルの補完スクリプトを出力する。


- **使用方法**:

```sh
x luarocks admin completion
```

### x luarocks admin add

rock または rockspec を rocks サーバーに追加する。


- **使用方法**:

```sh
x luarocks admin add
```

### x luarocks admin make_manifest

リポジトリのマニフェストファイルをコンパイルする。


- **使用方法**:

```sh
x luarocks admin make_manifest
```

### x luarocks admin refresh_cache

リモート rocks サーバーのローカルキャッシュを更新する。


- **使用方法**:

```sh
x luarocks admin refresh_cache
```

### x luarocks admin remove

rock または rockspec を rocks サーバーから削除する。


- **使用方法**:

```sh
x luarocks admin remove
```

### x luarocks help

コマンドのヘルプを表示する。


- **使用方法**:

```sh
x luarocks help
```

### x luarocks completion

シェルの補完スクリプトを出力する。


- **使用方法**:

```sh
x luarocks completion
```

### x luarocks build

rock をビルド/コンパイルする。


- **使用方法**:

```sh
x luarocks build
```

### x luarocks config

LuaRocks の設定に関する情報を問い合わせる。


- **使用方法**:

```sh
x luarocks config
```

### x luarocks doc

インストール済み rock のドキュメントを表示する。


- **使用方法**:

```sh
x luarocks doc
```

### x luarocks download

rocks サーバーから特定の rock ファイルをダウンロードする。


- **使用方法**:

```sh
x luarocks download
```

### x luarocks init

LuaRocks を使用して Lua プロジェクト用のディレクトリを初期化する。


- **使用方法**:

```sh
x luarocks init
```

### x luarocks lint

rockspec の構文をチェックする。


- **使用方法**:

```sh
x luarocks lint
```

### x luarocks list

現在インストールされている rock を一覧表示する。


- **使用方法**:

```sh
x luarocks list
```

### x luarocks make

rockspec を使用してカレントディレクトリのパッケージをコンパイルする。


- **使用方法**:

```sh
x luarocks make
```

### x luarocks new_version

rock の新バージョン用の rockspec を自動生成する。


- **使用方法**:

```sh
x luarocks new_version
```

### x luarocks pack

ソースまたはバイナリをパッケージして rock を作成する。


- **使用方法**:

```sh
x luarocks pack
```

### x luarocks path

現在設定されているパッケージパスを返す。


- **使用方法**:

```sh
x luarocks path
```

### x luarocks purge

ツリーからインストール済みの rock をすべて削除する。


- **使用方法**:

```sh
x luarocks purge
```

### x luarocks remove

rock をアンインストールする。


- **使用方法**:

```sh
x luarocks remove
```

### x luarocks search

LuaRocks サーバーを問い合わせる。


- **使用方法**:

```sh
x luarocks search
```

### x luarocks show

インストール済み rock の情報を表示する。


- **使用方法**:

```sh
x luarocks show
```

### x luarocks test

カレントディレクトリでテストスイートを実行する。


- **使用方法**:

```sh
x luarocks test
```

### x luarocks unpack

rock の内容を解凍する。


- **使用方法**:

```sh
x luarocks unpack
```

### x luarocks upload

rockspec を公開 rocks リポジトリにアップロードする。


- **使用方法**:

```sh
x luarocks upload
```

### x luarocks which

指定したモジュール名に対応するファイルを示す。


- **使用方法**:

```sh
x luarocks which
```

### x luarocks write_rockspec

rockspec ファイルのテンプレートを書き出す。


- **使用方法**:

```sh
x luarocks write_rockspec
```
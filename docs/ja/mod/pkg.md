---
url: /ja/mod/pkg.md
---
# x pkg

x を介してインストールされたすべてのパッケージ（ソフトウェア、プラグイン、言語）を管理します。検索、インストール、シンボリックリンク、環境変数のブートストラップ、ガベージコレクションに対応しています。

## 使用例

node のデフォルトバージョンをインストールして配置します

```sh
x pkg add node
```

java のダウンロード可能なすべてのバージョンを一覧表示します

```sh
x pkg ls -a node
```

node v20.11.1 の shim 実行ファイルを pkg の共通 bin ディレクトリにシンボリックリンクし、node をグローバルに有効化します

```sh
x pkg link node v20.11.1
```

指定した pkg パッケージを削除します

```sh
x pkg gc node
```

pkg のソフトウェアパッケージ情報を更新します

```sh
x pkg update
```

node のデフォルトバージョンの sociality を取得します

```sh
x pkg sociality get node
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x pkg try](/ja/mod/pkg/try.md) | 指定したパッケージを現在のシェルセッションの環境で試用するように設定します |
| [x pkg untry](/ja/mod/pkg/untry.md) | シェルセッション環境で試用中のパッケージを取り消します |
| [x pkg use](/ja/mod/pkg/use.md) | 指定したパッケージをグローバル環境に設定します |
| [x pkg unuse](/ja/mod/pkg/unuse.md) | 指定したパッケージが use link でリンクされている環境を削除します |
| [x pkg upgrade](/ja/mod/pkg/upgrade.md) | グローバル環境で使用している指定パッケージのバージョンを更新します（デフォルトは 'default' バージョンです） |
| [x pkg add](/ja/mod/pkg/add.md) | 指定したパッケージをインストールして配置します |
| [x pkg sociality](/ja/mod/pkg/sociality.md) | 指定した pkg パッケージの環境設定モード（sociality）を設定します |
| [x pkg link](/ja/mod/pkg/link.md) | shim 実行ファイルを pkg の共通 bin ディレクトリ（すでにグローバル PATH にある）にシンボリックリンクして pkg パッケージをグローバルに有効化します |
| [x pkg path](/ja/mod/pkg/path.md) | パッケージの bin ディレクトリを現在の環境の PATH に追加して pkg パッケージを有効にします（現在のシェルセッションでのみ有効） |
| [x pkg boot](/ja/mod/pkg/boot.md) | パッケージに必要な環境変数を設定します（例：java の JAVA_HOME） |
| [x pkg unboot](/ja/mod/pkg/unboot.md) | pkg モジュールがパッケージに設定した環境変数を消去します |
| [x pkg gc](/ja/mod/pkg/gc.md) | pkg パッケージを可能な限り回収します |
| [x pkg update](/ja/mod/pkg/update.md) | すべてのパッケージ pkg のメタデータ設定ファイルを更新します |
| [x pkg info](/ja/mod/pkg/info.md) | pkg のパッケージ情報を表示します |
| [x pkg which](/ja/mod/pkg/which.md) | bin ファイルのパスを表示します |
| [x pkg default_version](/ja/mod/pkg/default_version.md) | アプリケーションのデフォルトバージョンを検索します |
| [x pkg ls](/ja/mod/pkg/ls.md) | ダウンロード済みのすべてのソフトウェアを一覧表示します |
| [x pkg ll](/ja/mod/pkg/ll.md) | メタデータ内のすべての利用可能なパッケージを一覧表示します |
| [x pkg xbin](/ja/mod/pkg/xbin.md) | パッケージ用のラッパー関数を生成し、その bin パスを表示します |

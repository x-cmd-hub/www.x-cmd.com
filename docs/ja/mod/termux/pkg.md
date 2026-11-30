---
url: /ja/mod/termux/pkg.md
---
# x termux pkg

Termux の pkg コマンドの拡張版。

## 使用例

インストールするパッケージを対話的に検索して選択します。x termux pkg --fz の実行と同じです

```sh
x termux pkg
```

termux pkg で vim をインストール

```sh
x termux pkg install vim
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x termux pkg mirror](#x-termux-pkg-mirror) | ソフトウェアソースを管理し切り替える。termux-change-repo コマンドと同じ |
| [x termux pkg snap](#x-termux-pkg-snap) | Termux にないパッケージを自動でインストールして、目的のコマンドを実行する。手動インストールなしでコマンドを手早く使いたいときに便利です。 |
| [x termux pkg autoclean](#x-termux-pkg-autoclean) | apt キャッシュから古くなったパッケージをすべて削除する |
| [x termux pkg clean](#x-termux-pkg-clean) | apt キャッシュからすべてのパッケージを削除する |
| [x termux pkg files](#x-termux-pkg-files) | パッケージがインストールしたすべてのファイルを表示する |
| [x termux pkg install](#x-termux-pkg-install) | 指定したパッケージをインストールする |
| [x termux pkg list-all](#x-termux-pkg-list-all) | リポジトリで利用可能なすべてのパッケージを一覧表示する |
| [x termux pkg list-installed](#x-termux-pkg-list-installed) | インストール済みパッケージを一覧表示する |
| [x termux pkg reinstall](#x-termux-pkg-reinstall) | 指定したインストール済みパッケージを最新バージョンで再インストールする |
| [x termux pkg search](#x-termux-pkg-search) | クエリで検索パッケージ（例：名前や説明の一部） |
| [x termux pkg show](#x-termux-pkg-show) | 依存関係などの基本的なメタデータを表示する |
| [x termux pkg uninstall](#x-termux-pkg-uninstall) | 指定したパッケージをアンインストールする。設定ファイルは残される |
| [x termux pkg upgrade](#x-termux-pkg-upgrade) | インストール済みパッケージをすべて最新バージョンにアップグレードする |
| [x termux pkg update](#x-termux-pkg-update) | 設定したリポジトリから apt のデータベースを更新する |
| [x termux pkg help](#x-termux-pkg-help) | pkg コマンドのヘルプ情報を表示する |


### x termux pkg mirror

ソフトウェアソースを管理し切り替える。termux-change-repo コマンドと同じ


- **使用方法**:

```sh
x termux pkg mirror
```

### x termux pkg snap

Termux にないパッケージを自動でインストールして、目的のコマンドを実行する。手動インストールなしでコマンドを手早く使いたいときに便利です。


- **使用方法**:

```sh
x termux pkg snap <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 実行したいコマンド |


### x termux pkg autoclean

apt キャッシュから古くなったパッケージをすべて削除する


- **使用方法**:

```sh
x termux pkg autoclean
```

### x termux pkg clean

apt キャッシュからすべてのパッケージを削除する


- **使用方法**:

```sh
x termux pkg clean
```

### x termux pkg files

パッケージがインストールしたすべてのファイルを表示する


- **使用方法**:

```sh
x termux pkg files <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ |


### x termux pkg install

指定したパッケージをインストールする


- **使用方法**:

```sh
x termux pkg install|i <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ |


### x termux pkg list-all

リポジトリで利用可能なすべてのパッケージを一覧表示する


- **使用方法**:

```sh
x termux pkg list-all
```

### x termux pkg list-installed

インストール済みパッケージを一覧表示する


- **使用方法**:

```sh
x termux pkg list-installed
```

### x termux pkg reinstall

指定したインストール済みパッケージを最新バージョンで再インストールする


- **使用方法**:

```sh
x termux pkg reinstall <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ |


### x termux pkg search

クエリで検索パッケージ（例：名前や説明の一部）


- **使用方法**:

```sh
x termux pkg search <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 検索語 |


### x termux pkg show

依存関係などの基本的なメタデータを表示する


- **使用方法**:

```sh
x termux pkg show <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ |


### x termux pkg uninstall

指定したパッケージをアンインストールする。設定ファイルは残される


- **使用方法**:

```sh
x termux pkg uninstall <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ |


### x termux pkg upgrade

インストール済みパッケージをすべて最新バージョンにアップグレードする


- **使用方法**:

```sh
x termux pkg upgrade
```

### x termux pkg update

設定したリポジトリから apt のデータベースを更新する


- **使用方法**:

```sh
x termux pkg update
```

### x termux pkg help

pkg コマンドのヘルプ情報を表示する


- **使用方法**:

```sh
x termux pkg help
```
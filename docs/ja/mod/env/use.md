---
url: /ja/mod/env/use.md
---
# x env use

指定したパッケージをユーザー環境に追加します。`x pkg use` によるものです。

## 使用例

ユーザー環境で node を使用できるように設定する

```sh
x env use node
```

ユーザー環境を go のバージョン 1.17.13、python のバージョン pypy3.9-v7.3.9、node のバージョン v18.12.0 に設定する

```sh
x env use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

ユーザー環境で使われているすべてのパッケージをデフォルトバージョンにアップグレードする

```sh
x env use --upgrade --all
```

ユーザー環境で使われている jq、yq、fzf パッケージをデフォルトバージョンにアップグレードする

```sh
x env use --upgrade jq yq fzf
```

## 使用方法

```sh
x env use [OPTIONS] [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | パッケージとそのバージョン、書式: &lt;パッケージ名&gt;[=&lt;バージョン&gt;] |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 識別名、既定は X |
| `--sphereroot` |  | sphere ルートパス、既定は $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | パッケージが対象とするシステムと CPU アーキテクチャ。形式は &lt;os&gt;/&lt;arch&gt;（例: linux/x64）。指定しない場合は現在の環境のシステムと CPU アーキテクチャが使用される。 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x env use --upgrade](#x-env-use-upgrade) | グローバル環境で使用される指定パッケージのバージョンを更新します。デフォルトでは 'default' バージョンに更新します |


### x env use --upgrade

グローバル環境で使用される指定パッケージのバージョンを更新します。デフォルトでは 'default' バージョンに更新します


- **使用例**:

ユーザー環境で使われているすべてのパッケージをデフォルトバージョンにアップグレードする

```sh
x env use --upgrade --all
```

ユーザー環境で使われている jq、yq、fzf パッケージをデフォルトバージョンにアップグレードする

```sh
x env use --upgrade jq yq fzf
```

- **使用方法**:

```sh
x env use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | パッケージとそのバージョン、形式: &lt;パッケージ名&gt;[=&lt;アップグレードするバージョン&gt;] |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 識別名、既定は X |
| `--sphereroot` |  | sphere ルートパス、既定は $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | パッケージが対象とするシステムと CPU アーキテクチャ。形式は &lt;os&gt;/&lt;arch&gt;（例: linux/x64）。指定しない場合は現在の環境のシステムと CPU アーキテクチャが使用される。 |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x env use --upgrade --all](#x-env-use-upgrade-all) | グローバル環境で使用されているすべてのパッケージのバージョンを更新します |


### x env use --upgrade --all

グローバル環境で使用されているすべてのパッケージのバージョンを更新します


- **使用方法**:

```sh
x env use --upgrade --all
```
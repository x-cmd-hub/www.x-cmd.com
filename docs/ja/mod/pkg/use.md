---
url: /ja/mod/pkg/use.md
---
# x pkg use

指定したパッケージをグローバル環境に設定します

## 使用例

グローバル環境で node を使用できるよう設定する

```sh
x pkg use node
```

グローバル環境で go の 1.17.13 バージョン、python の pypy3.9-v7.3.9 バージョン、node の v18.12.0 バージョンを使えるよう設定する

```sh
x pkg use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

## 使用方法

```sh
x pkg use [OPTIONS] [SUB_COMMAND] <#n>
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
| [x pkg use --upgrade](#x-pkg-use-upgrade) | グローバル環境で使用される指定パッケージのバージョンを更新します。デフォルトでは 'default' バージョンに更新します |


### x pkg use --upgrade

グローバル環境で使用される指定パッケージのバージョンを更新します。デフォルトでは 'default' バージョンに更新します


- **使用例**:

グローバル環境で使用しているすべてのパッケージをデフォルトバージョンにアップグレードする

```sh
x pkg use --upgrade --all
```

グローバル環境で使用している jq、yq、fzf パッケージをデフォルトバージョンにアップグレードする

```sh
x pkg use --upgrade jq yq fzf
```

- **使用方法**:

```sh
x pkg use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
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
| [x pkg use --upgrade --all](#x-pkg-use-upgrade-all) | グローバル環境で使用されているすべてのパッケージのバージョンを更新します |


### x pkg use --upgrade --all

グローバル環境で使用されているすべてのパッケージのバージョンを更新します


- **使用方法**:

```sh
x pkg use --upgrade --all
```
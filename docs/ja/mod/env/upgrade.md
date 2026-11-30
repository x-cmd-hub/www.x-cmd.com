---
url: /ja/mod/env/upgrade.md
---
# x env upgrade

ユーザー環境内のパッケージを 'default' バージョンにアップグレードします。`x pkg upgrade` によるものです。

## 使用例

ユーザー環境で使われているすべてのパッケージをデフォルトバージョンにアップグレードする

```sh
x env upgrade --all
```

ユーザー環境で使われている jq、yq、fzf パッケージをデフォルトバージョンにアップグレードする

```sh
x env upgrade jq yq fzf
```

## 使用方法

```sh
x env upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | パッケージとそのバージョン、形式: &lt;パッケージ名&gt;[=&lt;アップグレードするバージョン&gt;] |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 識別名、既定は X |
| `--sphereroot` |  | sphere ルートパス、既定は $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | パッケージが対象とするシステムと CPU アーキテクチャ。形式は &lt;os&gt;/&lt;arch&gt;（例: linux/x64）。指定しない場合は現在の環境のシステムと CPU アーキテクチャが使用される。 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x env upgrade --all](#x-env-upgrade-all) | グローバル環境で使用されているすべてのパッケージのバージョンを更新します |


### x env upgrade --all

グローバル環境で使用されているすべてのパッケージのバージョンを更新します


- **使用方法**:

```sh
x env upgrade --all
```
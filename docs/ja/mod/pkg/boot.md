---
url: /ja/mod/pkg/boot.md
---
# x pkg boot

パッケージに必要な環境変数を設定します（例：java の JAVA_HOME）

## 使用例

node に必要な環境変数を設定します

```sh
x pkg boot node
```

## 使用方法

```sh
x pkg boot [OPTIONS] <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ名 |
| `#2` | パッケージのバージョン、指定しない場合はデフォルトバージョンが使用されます |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 識別名、既定は X |
| `--sphereroot` |  | sphere ルートパス、既定は $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | パッケージが対象とするシステムと CPU アーキテクチャ。形式は &lt;os&gt;/&lt;arch&gt;（例: linux/x64）。指定しない場合は現在の環境のシステムと CPU アーキテクチャが使用される。 |

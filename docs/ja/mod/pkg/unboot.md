---
url: /ja/mod/pkg/unboot.md
---
# x pkg unboot

pkg モジュールがパッケージに設定した環境変数を消去します

## 使用例

pkg モジュールが node に設定した環境変数を消去します

```sh
x pkg unboot node
```

## 使用方法

```sh
x pkg unboot [OPTIONS] <#1> <#2>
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

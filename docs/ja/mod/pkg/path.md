---
url: /ja/mod/pkg/path.md
---
# x pkg path

パッケージの bin ディレクトリを現在の環境の PATH に追加して pkg パッケージを有効にします（現在のシェルセッションでのみ有効）

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x pkg path --activate](#x-pkg-path-activate) | 指定した pkg パッケージを現在の環境に登録します |
| [x pkg path --deactivate](#x-pkg-path-deactivate) | 指定した pkg パッケージを現在の環境から登録解除します |
| [x pkg path add](#x-pkg-path-add) | 指定した pkg パッケージを現在の環境に登録します |
| [x pkg path rm](#x-pkg-path-rm) | 指定した pkg パッケージを現在の環境から登録解除します |


### x pkg path --activate

指定した pkg パッケージを現在の環境に登録します


- **使用方法**:

```sh
x pkg path --activate [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 識別名、既定は X |
| `--sphereroot` |  | sphere ルートパス、既定は $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | パッケージが対象とするシステムと CPU アーキテクチャ。形式は &lt;os&gt;/&lt;arch&gt;（例: linux/x64）。指定しない場合は現在の環境のシステムと CPU アーキテクチャが使用される。 |


### x pkg path --deactivate

指定した pkg パッケージを現在の環境から登録解除します


- **使用方法**:

```sh
x pkg path --deactivate [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 識別名、既定は X |
| `--sphereroot` |  | sphere ルートパス、既定は $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | パッケージが対象とするシステムと CPU アーキテクチャ。形式は &lt;os&gt;/&lt;arch&gt;（例: linux/x64）。指定しない場合は現在の環境のシステムと CPU アーキテクチャが使用される。 |


### x pkg path add

指定した pkg パッケージを現在の環境に登録します


- **使用方法**:

```sh
x pkg path add [OPTIONS] <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ名 |
| `#2` | パッケージのバージョン、指定しない場合はデフォルトバージョンが使用されます |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--sociality` |  | 指定した pkg パッケージの sociality を設定します。[app&#124;intrusive&#124;adaptive&#124;dev] |
| `--sphere` |  | sphere 識別名、既定は X |
| `--sphereroot` |  | sphere ルートパス、既定は $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | パッケージが対象とするシステムと CPU アーキテクチャ。形式は &lt;os&gt;/&lt;arch&gt;（例: linux/x64）。指定しない場合は現在の環境のシステムと CPU アーキテクチャが使用される。 |


### x pkg path rm

指定した pkg パッケージを現在の環境から登録解除します


- **使用方法**:

```sh
x pkg path rm [OPTIONS] <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ名 |
| `#2` | パッケージのバージョン、指定しない場合はデフォルトバージョンが使用されます |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 識別名、既定は X |
| `--sphereroot` |  | sphere ルートパス、既定は $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | パッケージが対象とするシステムと CPU アーキテクチャ。形式は &lt;os&gt;/&lt;arch&gt;（例: linux/x64）。指定しない場合は現在の環境のシステムと CPU アーキテクチャが使用される。 |

---
url: /ja/mod/install/--withtool.md
---
# x install --withtool

指定したパッケージマネージャーでインストールする


::: tip 既定では収録済みのインストール方法を検索します。--direct を付けると検索をスキップしてパッケージマネージャーを直接呼びます：
x install --withtool brew bun — brew で bun をインストールする収録済みの方法を検索

x install --withtool brew --direct bun — brew で bun を直接インストール
:::


## 使用例

brew で vim と bun をインストールする

```sh
x install --withtool brew vim bun
```

brew で vim と bun をインストールするコマンドを表示する（実行はしない）

```sh
x install --withtool brew --printcmd vim bun
```

brew で bun を直接インストールする（収録済みの方法をスキップ）

```sh
x install --withtool brew --direct bun
```

## 使用方法

```sh
x install --withtool [FLAGS] <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージマネージャー名（brew、apt、npm、pip、go、cargo、pixi、pkgx など） |
| `#2` | インストールするソフトウェア名 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--direct` | 収録済みのインストール方法をスキップし、直接パッケージマネージャーでインストールする |
| `--printcmd` | 指定したツールのインストールコマンドを表示する（実行はしない） |

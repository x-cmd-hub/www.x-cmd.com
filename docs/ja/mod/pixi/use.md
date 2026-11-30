---
url: /ja/mod/pixi/use.md
---
# x pixi use

ユーザー環境内のソフトウェアパッケージを管理します。デフォルトでは `x pixi use add <pkg> [pkg...]` または `pixi global install <pkg> [pkg...]` の実行と同等です。

## 使用例

ユーザー環境に jq をインストールする。`pixi global install jq` と同等。

```sh
x pixi use jq
```

ユーザー環境に fish シェルと jq をインストールする。`pixi global install fish jq` と同等。

```sh
x pixi use fish jq
```

ユーザー環境でソフトウェアパッケージをアンインストールする。`pixi global uninstall` コマンドの実行と同じです。

```sh
x pixi use rm jq
```

## 使用方法

```sh
x pixi use [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ名 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x pixi use add](#x-pixi-use-add) | ユーザー環境にパッケージをインストールする。`pixi global install` と同等。 |
| [x pixi use ls](#x-pixi-use-ls) | ユーザー環境にインストールされているすべての Pixi パッケージを一覧表示します。`pixi global ls` と同等。 |
| [x pixi use rm](#x-pixi-use-rm) | ユーザー環境でソフトウェアパッケージをアンインストールする。`pixi global uninstall` コマンドの実行と同じです。 |


### x pixi use add

ユーザー環境にパッケージをインストールする。`pixi global install` と同等。


- **使用方法**:

```sh
x pixi use add <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ名 |


### x pixi use ls

ユーザー環境にインストールされているすべての Pixi パッケージを一覧表示します。`pixi global ls` と同等。


- **使用方法**:

```sh
x pixi use ls
```

### x pixi use rm

ユーザー環境でソフトウェアパッケージをアンインストールする。`pixi global uninstall` コマンドの実行と同じです。


- **使用方法**:

```sh
x pixi use rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ名 |

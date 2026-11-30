---
url: /ja/mod/apt.md
---
# x apt

Debian/Ubuntu の apt コマンドを拡張するツール。

対話型 UI、ミラー管理、プロキシ設定、脆弱性スキャンなどを提供します。

sudo 権限が必要なコマンドをラップし、統一された `x apt <subcmd>` 形式を保証します。

## 使用例

対話型 app を使用して、利用可能なすべてのパッケージを検索します

```sh
x apt
```

apt のミラーソースを清華大学ミラー (TUNA) に設定する

```sh
x apt mirror set tuna
```

利用可能なミラーソースを一覧表示する

```sh
x apt mirror ls
```

apt を使用して curl をインストールする

```sh
x apt install curl
```

OSV-Scanner を使用して、インストール済みソフトウェアパッケージの依存関係に既知の脆弱がないか検査する

```sh
x apt osv
```

利用可能なパッケージの一覧を更新する

```sh
x apt update
```

## 使用方法

```sh
x apt [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apt` のサブコマンドまたはオプションを拡張する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x apt osv](/ja/mod/apt/osv.md) | OSV-Scanner を使用して、インストール済みソフトウェアパッケージの依存関係に既知の脆弱がないか検査する |
| [x apt mirror](/ja/mod/apt/mirror.md) | Debian/Ubuntu 用の apt ミラーを設定する |
| [x apt proxy](/ja/mod/apt/proxy.md) | apt が現在使用しているプロキシの表示または変更 |
| [x apt fz](/ja/mod/apt/fz.md) | fzf を対話型 UI として 사용하여、インストールするアプリケーションを選択します |
| [x apt install](/ja/mod/apt/install.md) | ソフトウェアやアプリケーションのインストール |
| [x apt ls](/ja/mod/apt/ls.md) | インストール済みソフトウェアを一覧表示する |
| [x apt la](/ja/mod/apt/la.md) | インストール可能なソフトウェアを一覧表示する（`x apt ls -A` と同等） |

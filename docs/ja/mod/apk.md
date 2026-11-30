---
url: /ja/mod/apk.md
---
# x apk

Alpine Package Keeper (apk) コマンド拡張ツール。

対話型 UI、ミラー管理、プロキシ設定、脆弱性スキャンなどを提供します。

## 使用例

対話型 APP を使用して、利用可能なすべてのパッケージを検索

```sh
x apk
```

apk のミラーソースを清華大学ミラー (TUNA) に設定

```sh
x apk mirror set tuna
```

利用可能なミラーソースを一覧表示

```sh
x apk mirror ls
```

apk を使用して curl をインストール

```sh
x apk install curl
```

OSV-Scanner を使用して、インストール済みソフトウェアパッケージの依存関係にある既存の脆弱性をチェックする

```sh
x apk osv
```

利用可能なパッケージの一覧を更新

```sh
x apk update
```

## 使用方法

```sh
x apk [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apk` のサブコマンドまたはオプションを拡張する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x apk osv](/ja/mod/apk/osv.md) | OSV-Scanner を使用して、インストール済みソフトウェアパッケージの依存関係にある既存の脆弱性をチェックする |
| [x apk mirror](/ja/mod/apk/mirror.md) | debian/ubuntu の apk ミラーを設定する |
| [x apk proxy](/ja/mod/apk/proxy.md) | apk が現在使用しているプロキシの表示または変更 |
| [x apk install](/ja/mod/apk/install.md) | ソフトウェアツールをインストールする（対話環境では既定で対話型 APP が使用される） |
| [x apk fz](/ja/mod/apk/fz.md) | fzf を対話型 UI として 사용하여、インストールするアプリケーションを選択 |
| [x apk ls](/ja/mod/apk/ls.md) | インストール済みのソフトウェアを一覧表示 |
| [x apk la](/ja/mod/apk/la.md) | インストール可能なソフトウェアを一覧表示 |

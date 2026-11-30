---
url: /ja/mod/env/untry.md
---
# x env untry

現在のシェルセッションから指定したパッケージを削除します。`x pkg untry` によるものです。

## 使用例

現在のシェルセッションで `try` の bun と go を取り消す

```sh
x env untry bun go
```

## 使用方法

```sh
x env untry [OPTIONS] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | pkg アプリケーションとそのバージョン、形式: &lt;パッケージ名&gt;=&lt;バージョン番号&gt; |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--sphere` |  | sphere 識別名、既定は X |
| `--sphereroot` |  | sphere ルートパス、既定は $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | パッケージが対象とするシステムと CPU アーキテクチャ。形式は &lt;os&gt;/&lt;arch&gt;（例: linux/x64）。指定しない場合は現在の環境のシステムと CPU アーキテクチャが使用される。 |

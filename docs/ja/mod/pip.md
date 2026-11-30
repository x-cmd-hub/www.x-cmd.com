---
url: /ja/mod/pip.md
---
# x pip

強化された pip コマンド


::: info 'pip' のオプションを拡張します。
公式ウェブサイト https://pip.pypa.io/en/stable/ を参照してください。

詳細は `x pip help` を参照してください。
:::


## 使用方法

```sh
x pip [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `pip` のサブコマンドまたはオプションを拡張する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x pip --nv](#x-pip-nv) | 対話型 UI を使ってインストールするアプリを選択する |
| [x pip install](#x-pip-install) | パッケージをインストールする |
| [x pip audit](#x-pip-audit) | 既知の脆弱性を含むパッケージがないか Python 環境をスキャンする |


### x pip --nv

対話型 UI を使ってインストールするアプリを選択する


- **使用方法**:

```sh
x pip --nv
```

### x pip install

パッケージをインストールする


- **使用方法**:

```sh
x pip install <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アプリケーション名 |


### x pip audit

既知の脆弱性を含むパッケージがないか Python 環境をスキャンする


- **使用方法**:

```sh
x pip audit
```
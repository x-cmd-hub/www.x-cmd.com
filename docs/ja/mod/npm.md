---
url: /ja/mod/npm.md
---
# x npm

Node パッケージマネージャー


::: info 'npm' のサブコマンドとオプションを拡張します。
公式サイトは https://docs.npmjs.com です。

詳細は `x npm help` を参照してください。
:::


## 使用方法

```sh
x npm [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `npm` コマンドとそのオプションを拡張します |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x npm ddgo](#x-npm-ddgo) | DuckDuckGo で npm に関する情報を検索する |
| [x npm ddgoai](#x-npm-ddgoai) | DuckDuckGo と AI モジュールを使って npm に関するコンテンツ一覧を要約する |
| [x npm install](#x-npm-install) | npm パッケージとその依存関係をインストールする |


### x npm ddgo

DuckDuckGo で npm に関する情報を検索する


- **使用例**:

changelog 生成用の npm パッケージを検索する

```sh
x npm : gen changelong package
```

- **使用方法**:

```sh
x npm ddgo|: <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 検索キーワード |


### x npm ddgoai

DuckDuckGo と AI モジュールを使って npm に関するコンテンツ一覧を要約する


- **使用例**:

ddgo モジュールと ai モジュールを使って、npm の git hooks ツールに関するコンテンツ一覧を要約する

```sh
x npm :: git hooks tool
```

- **使用方法**:

```sh
x npm ddgoai|:: <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 対象キーワード |


### x npm install

npm パッケージとその依存関係をインストールする


- **使用方法**:

```sh
x npm install|i [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--nv` | npm 依存関係の対話的選択を有効にする |

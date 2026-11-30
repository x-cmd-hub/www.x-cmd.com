---
url: /ja/mod/nanorc.md
---
# x nanorc

nano の構文ハイライト (126 種類のファイル形式) と推奨設定をワンクリックでセットアップ。すばやく有効化、更新、削除できます


::: tip 高速入力のためのエイリアス:
- `x nanorc teardown` -&gt; `x nanorc tdown`
- `x nanorc status` -&gt; `x nanorc cat`
:::


## 使用例

構文ハイライト付きの nano エディタをセットアップする

```sh
x nanorc setup
```

nano の設定を削除する

```sh
x nanorc tdown
```

インストール済みの構文ファイルを一覧表示する

```sh
x nanorc ls
```

構文ファイルを最新バージョンに更新する

```sh
x nanorc update
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x nanorc setup](#x-nanorc-setup) | nano の構文ハイライトと設定をセットアップする |
| [x nanorc tdown](#x-nanorc-tdown) | nano の設定と構文ハイライトファイルを削除する |
| [x nanorc update](#x-nanorc-update) | nano の構文ハイライトファイルを最新バージョンに更新する |
| [x nanorc ls](#x-nanorc-ls) | インストール済みの nano 構文ハイライトファイルを一覧表示する |
| [x nanorc status](#x-nanorc-status) | nano の設定状態と内容を表示する |


### x nanorc setup

nano の構文ハイライトと設定をセットアップする


- **使用例**:

nano の構文ハイライトファイルをダウンロードして設定する

```sh
x nanorc setup
```

- **使用方法**:

```sh
x nanorc setup
```

### x nanorc tdown

nano の設定と構文ハイライトファイルを削除する


- **使用例**:

setup でインストールされたすべての nano 設定ファイルを削除する

```sh
x nanorc tdown
```

- **使用方法**:

```sh
x nanorc tdown|teardown
```

### x nanorc update

nano の構文ハイライトファイルを最新バージョンに更新する


- **使用例**:

最新の構文ハイライトファイルをダウンロードする

```sh
x nanorc update
```

- **使用方法**:

```sh
x nanorc update
```

### x nanorc ls

インストール済みの nano 構文ハイライトファイルを一覧表示する


- **使用例**:

インストール済みのすべての nanorc ファイルを表示する

```sh
x nanorc ls
```

- **使用方法**:

```sh
x nanorc ls
```

### x nanorc status

nano の設定状態と内容を表示する


- **使用例**:

~/.nanorc の状態と x-cmd スタイルが有効かどうかを表示する

```sh
x nanorc status
```

- **使用方法**:

```sh
x nanorc status
```
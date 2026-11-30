---
url: /ja/mod/claude/doubao.md
---
# x claude doubao

claude-code を起動して doubao モデルに接続します。


::: tip
`x doubao --cfg codingapikey="<your api key>"` を使って API キーを設定し、claude-code が doubao コードモデルに正しくアクセスできるようにする
:::


## 使用例

claude-code を起動して doubao モデルに接続します。

```sh
x claude doubao
```

対話モードで設定を初期化する

```sh
x doubao init
```

デフォルトモデルを doubao-seed-code-preview-latest に設定する。

```sh
x doubao --cfg model="doubao-seed-code-preview-latest"
```

## 使用方法

```sh
x claude doubao
```
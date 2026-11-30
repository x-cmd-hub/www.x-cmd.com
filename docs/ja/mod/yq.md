---
url: /ja/mod/yq.md
---
# x yq

yq (YAML Query) は YAML・JSON・XML 向けの軽量なプロセッサで、主に YAML データのクエリと抽出に使われます。

`x yq` は yq コマンドを基盤とし、yq の利便性を高めるために設計された拡張モジュールです。具体的な拡張点は次のとおりです：
1. yq コマンドのインストールを簡略化：現在の環境に yq コマンドがない場合、`x yq` は x-cmd の pkg 仕組みを用いて利用者の環境に手を加えることなく yq をダウンロード・インストールします。
2. `repl` コマンドの提供：fzf を用いて YAML データを対話的に読み込み、走査する方法を提供します。

## 使用例

対話モードを有効にして `x ascii --yml` コマンドの結果を処理する

```sh
x ascii --yml | x yq r
```

対話モードを有効にして test.yml を処理する

```sh
x yq r test.yml
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x yq repl](/ja/mod/yq/repl.md) | 対話的 YAML ビューアを使って YAML データを読み込み、走査する |
| [x yq --cmd](/ja/mod/yq/--cmd.md) | yq コマンドを直接実行する |

---
url: /ja/mod/jq.md
---
# x jq

jq は 2012 年に Stephen Dolan によって開発された軽量な JSON 処理ツールです。

`x jq` は jq コマンドを基盤とする拡張モジュールで、jq の使用体験を向上させるために設計されています。具体的な拡張点は次のとおりです。
1. jq コマンドのインストールを簡略化：現在の環境に jq が見つからない場合、`x jq` はユーザー環境に影響を与えることなく x-cmd のパッケージシステム経由で jq をダウンロード・インストールします。
2. `repl` コマンドの提供：fzf を使って JSON データを対話的に読み取る方法と探索する方法を提供します。

## 使用例

例: JSON ファイルから name フィールドを取り出す

```sh
x jq '.name' data.json
```

例: JSON 配列の各要素を順に処理する

```sh
x jq '.items[]' data.json
```

例: 対話モードを有効にして x ascii の出力を処理する

```sh
x ascii --json | x jq r
```

例: 対話モードを有効にして test.json を処理する

```sh
x jq r test.json
```

例: 新しい JSON オブジェクトを作成する

```sh
x jq -n '{"key":"value"}'
```

例: 18 歳より上のユーザーを絞り込む

```sh
x jq '.[] | select(.age > 18)' users.json
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x jq open](/ja/mod/jq/open.md) | ブラウザで jqplay.org のサイトを開く。 |
| [x jq repl](/ja/mod/jq/repl.md) | 対話型 JSON ビューアーを使って JSON データを読み取ったり探索したりする |
| [x jq --cmd](/ja/mod/jq/--cmd.md) | jq コマンドを直接実行する |

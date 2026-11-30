---
url: /ja/mod/feishu/react.md
---
# x feishu react

Feishu メッセージを監視し、指定したモードに応じて自動応答する

## 使用例

デフォルトモード（エコー）で開始し、元のメッセージを返す

```sh
x feishu react
```

対話型REPLモードで開始し、メッセージをコマンドとして実行して出力を返す

```sh
x feishu react --runner repl
```

通信が動作しているか確認するための簡単なエコーサービスを開始する

```sh
x feishu react --runner echo
```

## 使用方法

```sh
x feishu react [OPTIONS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | メッセージリアクターのタイムアウト |
| `--runner` &lt;name&gt; |  | リアクターの実行モード |

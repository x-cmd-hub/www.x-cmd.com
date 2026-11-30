---
url: /ja/mod/qywx/react.md
---
# x qywx react

WXwork のメッセージを待ち受け、指定モードに応じて自動返信する

## 使用例

デフォルトモード (echo) で開始し、元のメッセージを返す

```sh
x qywx react
```

対話型 REPL モードを開始し、メッセージをコマンドとして実行して出力を返す

```sh
x qywx react --runner repl
```

通信が正常か確認するためのシンプルなエコーサービスを開始する

```sh
x qywx react --runner echo
```

## 使用方法

```sh
x qywx react [OPTIONS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | メッセージリアクターのタイムアウト |
| `--runner` &lt;name&gt; |  | リアクターの実行モード |

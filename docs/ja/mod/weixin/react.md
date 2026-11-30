---
url: /ja/mod/weixin/react.md
---
# x weixin react

WeChat メッセージを監視し、指定モードに応じて自動で返信

## 使用例

デフォルトモード（echo）で開始し、元のメッセージを返す

```sh
x weixin react
```

対話型 REPL モードを開始し、受信したメッセージをコマンドとして実行して出力を返します

```sh
x weixin react --runner repl
```

通信が正常に動作するか確認するためのシンプルなエコーサービスを開始

```sh
x weixin react --runner echo
```

## 使用方法

```sh
x weixin react [OPTIONS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | メッセージリアクターのタイムアウト |
| `--runner` &lt;name&gt; |  | リアクターの実行モード |

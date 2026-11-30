---
url: /ja/mod/telegram/react.md
---
# x telegram react

Telegram メッセージを待ち受け、指定モードに基づいて自動返信する

## 使用例

デフォルトモード（echo）で開始し、元のメッセージを返す

```sh
x telegram react
```

対話型 REPL モードを開始し、メッセージをコマンドとして実行して出力を返す

```sh
x telegram react --runner repl
```

通信が正常に動作しているか確認するためのシンプルなエコーサービスを開始する

```sh
x telegram react --runner echo
```

## 使用方法

```sh
x telegram react [OPTIONS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | メッセージリアクターのタイムアウト |
| `--runner` &lt;name&gt; |  | リアクターの実行モード |

---
url: /ja/mod/telegram/listen.md
---
# x telegram listen

Telegram メッセージをロングポーリングする

## 使用例

Telegram メッセージのロングポーリングリスナーを開始する

```sh
x telegram listen
```

リスナーを開始し、メッセージをデータファイルに保存する

```sh
x telegram listen --fp
```

メッセージを JSON 形式で出力する

```sh
x telegram listen --json
```

## 使用方法

```sh
x telegram listen [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--fp` | 受信したメッセージをデータファイルに保存する |
| `--json` | メッセージを JSON 形式で出力する |
| `--timeout` | タイムアウト（秒） |
| `--offset` | 開始オフセット |

---
url: /ja/mod/notify.md
---
# x notify

OS ネイティブなバックエンド (macOS、Linux、Windows / WSL) を使用して、クロスプラットフォームのデスクトップ通知を送信します


::: tip
バックエンドの依存関係: macOS では osascript、Linux では notify-send (libnotify)、Windows / WSL では PowerShell。
:::

::: tip
msg と title 内の引用符とバックスラッシュは、プラットフォームに応じて自動的にエスケープされます。
:::

::: tip
macOS の `display notification` はカスタムアイコンをサポートしていません。macOS では --icon は無視されます。
:::


## 使用例

例: デフォルトのタイトルで通知を送信する

```sh
x notify "build finished"
```

例: カスタム通知タイトルを使用する

```sh
x notify --title "Build" "build finished"
```

例: Linux/Windows でカスタムアイコンを使用する

```sh
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "task done"
```

## 使用方法

```sh
x notify <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 通知メッセージ |

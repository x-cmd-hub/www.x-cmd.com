---
url: /ja/mod/claw/restart.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> restart

x claw のバックグラウンドサービスを再起動し、IM プラットフォームに再接続する


::: tip x-claw-service デーモンを再起動し、すべてのアクティブな IM 接続を復元します。
アクティブな IM チャットがない場合、自动で接続されるプラットフォームはありません。

接続の管理には `x claw connect <im>` / `x claw disconnect <im>` を使用してください。
:::


## 使用例

シナリオ: サービスを再起動してアクティブな IM 接続を復元する

```sh
x claw restart
```

シナリオ: 設定変更後にゲートウェイを再起動する

```sh
x claw restart
```

## 使用方法

```sh
x claw restart
```
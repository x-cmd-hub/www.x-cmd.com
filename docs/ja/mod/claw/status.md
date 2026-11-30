---
url: /ja/mod/claw/status.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> status

ゲートウェイサービスの状態を表示する


::: tip デフォルトでは Overview / Heartbeat / IM Connections / Cron Jobs を含む人間向けのブロック形式で出力します。
機械可読な出力が必要な場合は `x claw status --yaml` を使ってください。
:::


## 使用例

シナリオ: ゲートウェイが稼働中かをすばやく確認し、IM 接続とエージェントの状態を調べます

```sh
x claw status
```

シナリオ: スクリプトで解析できるよう YAML を出力する

```sh
x claw status --yaml
```

## 使用方法

```sh
x claw status [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yaml` | 機械可読な YAML を出力する（従来版の x claw status と同じ動作） |

---
url: /ja/mod/claw/cookbook-5.md
---

# Telegram を AI エージェントに接続

`x telegram` は Telegram のボットへの接続を提供します。`x claw` と組み合わせれば、Telegram の中から直接 AI エージェントと対話できます。

## Telegram のボットを作る

1. [BotFather](https://t.me/botfather) チャンネルを追加します

2. /newbot コマンドを送り、表示された指示に従ってボットの名前とユーザー名を設定します（「bot」で終わっている必要があります）。
- 作成に成功すると、BotFather が API Token を表示します。コピーして保存してください。

![BotFather](/ja/image/mod/openclaw.5_1.webp)

## 初期設定

トークンを設定します:

```bash
x telegram init
```

## サービスを起動

```bash
x telegram bot service start
```

サービスはバックグラウンドで動作します。

## Claw を起動

```bash
x claw start
```

## 使い始める

Telegram でボットにメッセージを送ります。`x claw` が Claude Code 経由で自動で受信し、処理して返答します。

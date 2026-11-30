---
url: /ja/mod/claw/cookbook-4.md
---

# WeChat Work を AI エージェントに接続

`x qywx` は WeChat Work のボットへの接続を提供します。`x claw` と組み合わせれば、WeChat Work の中から直接 AI エージェントと対話できます。

## WeChat Work のボットを作る

1. WxWork クライアントで「ワークベンチ」-「スマートロボット」を開き、「ロボットを作成」-「手動で作成」を選び、API モードを選んで作成します

![ロボットを作成](/ja/image/mod/openclaw.8_1.webp)
![API モードを選んで作成](/ja/image/mod/openclaw.8_2.webp)

2. 「ロング接続」モードで作成し、**Bot ID** と **Secret** を取得して、後で使えるように保存しておきます

![ロング接続を選んで認証情報を取得](/ja/image/mod/openclaw.8_3.webp)

## 初期設定

認証情報を設定します:

```bash
x qywx init
```

## サービスを起動

```bash
x qywx abot service start
```

サービスはバックグラウンドで動作します。

## Claw を起動

```bash
x claw start
```

## 使い始める

WeChat Work でボットにメッセージを送ります。`x claw` が Claude Code 経由で自動で受信し、処理して返答します。

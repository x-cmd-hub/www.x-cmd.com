---
url: /ja/mod/feishu/login.md
---
# x feishu login

QR コードをスキャンして Feishu ボットを作成するためのログイン


::: tip Feishu ボットのログイン (x feishu login)
用途: Feishu アプリで QR コードをスキャンして Feishu スマートボットを作成します

このコマンドは app_id と app_secret を取得し、自動的に設定に保存します

ログイン成功後、スマートボットの機能をそのまま利用できます



実行環境の自動検出:

  対話型ターミナル - ブロッキングモード。QR スキャン待ちを受け、設定を保存します

  非ターミナル (エージェント/パイプ) - 非ブロッキングモード。QR コードとセッションを即座に返します



エージェントのワークフロー:
  1. x feishu login          - QR コードを取得
  2. x feishu login --check   - 状態を確認。スキャン成功時に設定を保存します
:::


## 使用例

QRコードをスキャンしてログインし、Feishu ボットを作成する

```sh
x feishu login
```

ログイン状態を確認する（エージェントモード）

```sh
x feishu login --check
```

## 使用方法

```sh
x feishu login
```
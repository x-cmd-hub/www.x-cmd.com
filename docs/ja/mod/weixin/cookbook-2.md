---
url: /ja/mod/weixin/cookbook-2.md
---

# WeChat を AI Agent に接続する

`x weixin` は WeChat ボットへの接続を用意します。`x claw` があれば、ログインしてボットサービスを起動したあと、WeChat から直接 AI Agent とやり取りできます。

## WeChat ボットにログインする

まず WeChat ボットアカウントにログインします:

```bash
x weixin login
```

![x weixin login](/ja/image/mod/weixin_login.webp)

ログインに成功すると認証情報はローカルに保存されるので、以後の利用で再度ログインする必要はありません。

## サービスを起動する

次のコマンドを実行して WeChat ボットサービスを起動します:

```bash
x weixin bot service start
```

このサービスはバックグラウンドで動作します。

## Claw を起動する

次に Claw サービスを起動します:

```bash
x claw start
```

## 使い始める

WeChat で **WeChatClawBot** にメッセージを送ります。`x claw` が自動で受け取り、Claude Code を介して処理して返信します。

![run](/ja/image/mod/claw.1_3.webp)

---
url: /ja/mod/feishu.md
---
# x feishu

x feishu を使用して Feishu メッセージを送信します。


::: tip Webhook ボット (x feishu bot)
用途: グループへの一方向通知。例: CI/CD ビルド通知 (GitHub Actions)、サーバー監視アラート

セットアップ: https://x-cmd.com/mod/feishu/cookbook-1
:::

::: tip スマートボット (x feishu abot)
用途: バックグラウンドリスナーサービスを通じてメッセージを送受信します。例: x claw と連携してプライベート AI アシスタントにする

初回セットアップには app_id と app_secret が必要です (Feishu オープンプラットフォームでのアプリ作成時に取得)

設定コマンド: x feishu --cfg app_id=&lt;id&gt; app_secret=&lt;secret&gt;

セットアップガイド: https://open.feishu.cn/document/develop-an-echo-bot/introduction
:::

::: tip リスニングモードは2種類あります:
1. --admin — プライベートチャットモード（デフォルト）

   ボット作成者とボットとのプライベートチャットをリスニングします

   初回起動時は owner chat_id の設定が必要です

   設定コマンド: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — グループチャットモード

   chat_id なし: 全グループ一覧を自動取得し、各グループをリスニングします

   chat_id あり: 指定したグループをリスニングします
:::

::: tip
chat_id の取得方法: ページ -&gt; 右上の設定 -&gt; 下の方にあります
:::

::: tip Feishu スマートボットを claw と連携してプライベート AI アシスタントにする:
1. app_id、app_secret、owner chat_id を設定
2. Feishu のバックグラウンドリスナーサービスを開始: x feishu abot service start
3. x claw を起動して Feishu と接続: x claw start --feishu
:::


## 使用例

対話モードで設定を初期化する

```sh
x feishu init
```

テキストタイプのメッセージを Feishu グループに送信する

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

インテリジェントボットを使用してテキストメッセージを送信する

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

インテリジェントボットのリスナーサービスを開始する（プライベートチャットモード）

```sh
x feishu abot service start
```

グループチャットモードで開始し、すべてのグループを監視する

```sh
x feishu abot service start --group
```

グループチャットモードで開始し、指定したグループのメッセージを監視する

```sh
x feishu abot service start --group <chat_id>
```

リスナーサービスを停止する（プライベートチャットモード）

```sh
x feishu abot service stop
```

グループチャットモードのリスナーサービスを停止する

```sh
x feishu abot service stop --group
```

リスナーサービスを再起動する（プライベートチャットモード）

```sh
x feishu abot service restart
```

リスナーサービスの状態を確認する（プライベートチャットモード）

```sh
x feishu abot service status
```

指定したチャットのサービスログを表示する

```sh
x feishu abot service log <chat_id>
```

対話型REPLモードで開始し、メッセージをコマンドとして実行して出力を返す

```sh
x feishu react --runner repl
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x feishu send](/ja/mod/feishu/send.md) | Feishu グループボット（Webhook）を使用してメッセージを送信する（`x feishu bot send` と同等） |
| [x feishu bot](/ja/mod/feishu/bot.md) | Feishu グループボット（Webhook）を使用してメッセージを送信する |
| [x feishu abot](/ja/mod/feishu/abot.md) | Feishu インテリジェントボットを使用してメッセージを送信し、リスナーサービスを管理する |
| [x feishu listen](/ja/mod/feishu/listen.md) | Feishu メッセージ用のロングポーリングリスナー |
| [x feishu group](/ja/mod/feishu/group.md) | Feishu のグループを一覧表示し、グループ情報とメンバーを取得する |
| [x feishu parse](/ja/mod/feishu/parse.md) | Feishu メッセージを解析し、メディアファイルを自動ダウンロードする |
| [x feishu react](/ja/mod/feishu/react.md) | Feishu メッセージを監視し、指定したモードに応じて自動応答する |
| [x feishu init](/ja/mod/feishu/init.md) | 対話モードを使って設定を初期化する |
| [x feishu login](/ja/mod/feishu/login.md) | QR コードをスキャンして Feishu ボットを作成するためのログイン |
| [x feishu --cur](/ja/mod/feishu/--cur.md) | 現在のセッションの既定値の管理 |
| [x feishu --cfg](/ja/mod/feishu/--cfg.md) | Feishu の設定を管理する |

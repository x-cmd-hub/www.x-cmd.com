---
url: /ja/mod/tailer.md
---
# x tailer

エージェント向けのメッセージキューフレームワーク。



A2A（エージェント間）メッセージ通信向けに、複数ライター・単一リーダーの

モードをサポートします。


::: tip run でリスナーを起動し、send でメッセージを送信します。
メッセージハンドラーをカスタマイズするには、環境変数 ___X_CMD_TAILER_HANDLE を設定します。
:::


## 使用例

例: メッセージキューのリスナーを起動する

```sh
x tailer run /tmp/mq
```

例: キューにメッセージを送信する

```sh
x tailer send /tmp/mq "hello world"
```

例: GC しきい値を 20000 メッセージに設定する

```sh
x tailer run --gc 20000 /tmp/mq
```

例: 保留中のメッセージ数を照会する

```sh
x tailer pending /tmp/mq
```

例: サブスクリプションディレクトリに mymq キューを購読させる

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

例: 一度きりの購読、公開後に自動的に解除されます

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

例: mymq の購読を解除する

```sh
x tailer unsub /tmp/subscriptions mymq
```

例: すべての購読者に向けてメッセージを配信する

```sh
x tailer pub /tmp/subscriptions
```

例: 一度きりの購読者に向けて配信する

```sh
x tailer pub --once /tmp/subscriptions
```

例: 10000 メッセージでスループットとレイテンシーをテストする

```sh
x tailer test --count 10000
```

例: テスト用に Docker コンテナ内で送信を実行する

```sh
x tailer test --docker 10000
```

例: bash:3 イメージと sh shell でテストする

```sh
x tailer test --docker --docker-image bash:3 --docker-shell sh 20000
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tailer run](/ja/mod/tailer/run.md) | メッセージキューのリスナーを起動し、メッセージを継続的に読み取って処理する |
| [x tailer send](/ja/mod/tailer/send.md) | キューにメッセージを送信する |
| [x tailer pending](/ja/mod/tailer/pending.md) | キュー内の保留中のメッセージ数を照会する |
| [x tailer stop](/ja/mod/tailer/stop.md) | 実行中のメッセージキューリスナーを停止する |
| [x tailer sub](/ja/mod/tailer/sub.md) | メッセージキューを購読する |
| [x tailer unsub](/ja/mod/tailer/unsub.md) | メッセージキューの購読を解除する |
| [x tailer pub](/ja/mod/tailer/pub.md) | すべての購読者に向けてメッセージを配信する |
| [x tailer test](/ja/mod/tailer/test.md) | tailer のスループットとレイテンシ performancesをテストする |
| [x tailer sublist](/ja/mod/tailer/sublist.md) | すべての購読者を一覧表示する |
| [x tailer service](/ja/mod/tailer/service.md) | ゲートウェイサービスを管理する |

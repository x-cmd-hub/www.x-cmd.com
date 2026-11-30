---
url: /ja/mod/telegram/cookbook-1.md
---

# x telegram - Telegram グループボットでメッセージを送る

## 初期設定: Bot Token と Chat ID を設定する

Telegram ボットでメッセージを送るには、まず Bot Token と Chat ID を取得します。次の手順で進めてください:

::::ol
:::li Telegram ボットを作成する
Telegram で `BotFather` を検索し、その指示に従って新しいボットを作成します。一意な Bot Token が発行されます
:::

:::li Chat ID を取得する
オンラインのツールや Telegram Bot API を使って、対象グループやチャンネルの Chat ID を取得できます。Chat ID は対象グループやチャンネルを識別するための数値です
:::
::::

Bot Token と Chat ID が揃ったら、`init` コマンドまたは `--cfg` コマンドで初期設定を完了します。`init` コマンドは情報入力を一つずつ促しながら案内します。

```sh
x telegram init
```

**Telegram 画像デモ**

::: tip
Bot Token と Chat ID は --cfg コマンドで直接追加することもできます
:::

Bot Token と Chat ID は `--cfg` コマンドで直接追加することもできます:

```sh
x telegram --cfg token=<your_bot_token> chat=<your_chat_id>
```

## シンプルなテキストメッセージを送る

初期設定が終われば、シンプルなテキストメッセージを送れます:

```sh
x telegram send --text "x-cmd 新しいバージョンを無事にリリースしました"
```

**Telegram 画像デモ**

## 画像メッセージを送る

画像メッセージを送るには、画像ファイルのパスを指定します:

```sh
x telegram send --image --file_path ./image.jpg
```

**Telegram 画像デモ**

## その他の種類のメッセージを送る

`x telegram` は動画、音声、ドキュメントなどさまざまな種類のメッセージに対応しています。完全なコマンド一覧とパラメータの説明は `x telegram --help` を参照してください。たとえば動画を送信するには次のようにします:

```sh
x telegram send --video --file_path ./video.mp4
```

## 別のボットやグループを使ってメッセージを送る

`x telegram` は複数のボットとグループの設定を管理できます。

### `--token` と `--chat_id` パラメータを使う

一時的に別の Bot Token や Chat ID を指定してメッセージを送ることもできます:

```sh
x telegram send --text --token <your_bot_token> --chat <your_chat_id> "テストメッセージ"
```

**Telegram 画像デモ**

### 設定プロファイルを使う

`qywx` と同じように、複数のボットとグループを管理するための設定プロファイルを作成できます。

まず `mybot` という名前のプロファイルを作り、Bot Token と Chat ID をこのプロファイルに保存します:

```sh
x telegram --cfg set --profile mybot token=<your_bot_token> chat=<your_chat_id>
```

あとは `mybot` プロファイルを使ってメッセージを送れます:

```sh
x telegram :mybot send --text "mybot からのテストメッセージ"
```

**Telegram 画像デモ**

::: warning
`<your_bot_token>` と `<your_chat_id>` は実際の Bot Token と Chat ID に置き換えることを忘れずに
:::

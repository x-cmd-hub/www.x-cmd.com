---
url: /ja/mod/discord/cookbook-1.md
---

# x discord - Discord グループボットでメッセージを送る

## 設定を初期化して Webhook URL を設定する

Discord グループボットでメッセージを送るには、まず Webhook URL を取得する必要があります。次の手順で進めてください:

::::ol
:::li チャネルの設定を開く
Discord サーバーの中で、メッセージを送りたいチャンネルを探します
:::

:::li 設定を開く
チャンネルの右上にある歯車のアイコン（設定）をクリックします
:::

:::li Webhook を作成する
左のメニューで "Webhook" を選び -> "Create Webhook" をクリックします
:::

:::li 設定して保存する
Webhook の名前とアバターを設定し（任意）、"Create" をクリックします。生成された Webhook URL が表示されます
:::
::::

Webhook URL を取得したら、`init` コマンドで指定の位置に貼り付ければ、初期化の設定をすばやく終えられます。

```sh
x discord init
```

**Discord 画像デモ**

::: tip
次のコマンドを実行して Webhook URL を追加することもできます
:::

次のコマンドを実行して Webhook URL を追加することもできます:

```sh
x discord --cfg webhook=<webhook_URL>
```

## シンプルなテキストメッセージを送る

初期化の設定が終われば、メッセージの内容を指定するだけで、Discord チャンネルにメッセージを送れます。

```sh
x discord send --text "x-cmd 新しいバージョンを無事にリリースしました！"
```

**Discord 画像デモ**

## 埋め込みメッセージを送る (Card)

Discord はより豊かなメッセージ形式に対応しています。埋め込みメッセージ (Card) を使えば、タイトル、説明、画像、フィールドなどの情報を含められます。

```sh
x discord send --card \
  --username "x-cmd Bot" \
  --avatar_url "https://example.com/avatar.png" \
  --title "新しいバージョンをリリースしました！" \
  --description "x-cmd 新バージョン v1.0.0 を無事にリリースしました！" \
  --url "https://x-cmd.com" \
  --color 16711680  # 赤
```

**Discord 画像デモ**

## ファイルを送る

`--file` パラメータを使えば、ローカルのファイルを Discord チャンネルに送れます。

```sh
x discord send --file --file_path ./my_image.png
```

**Discord 画像デモ**

## 異なるグループボットでメッセージを送る

`x discord` は必要に応じて異なるグループボットを選んでメッセージを送信できます。

### `--webhook` パラメータを使う

一時的に別のグループボットの Webhook URL を使いたい場合は、`--webhook` パラメータが便利です。

```sh
x discord send --text --webhook <webhook> "テスト"
```

**Discord 画像デモ**

### 設定ファイルのプロファイルを使う

::: tip
設定ファイルで異なる Discord ボットを管理する
:::

設定ファイルで異なる Discord ボットを管理することもできます。
まず `mybot` という名前のプロファイルを作り、指定した `<webhook>` をこのプロファイルに保存します:

```sh
x discord --cfg set --profile mybot webhook=<webhook>
```

あとは `mybot` プロファイルに設定した Webhook URL を使ってメッセージを送れます:

```sh
# 接頭辞 `:` で使用するプロファイルを指定します
x discord :mybot send --text "テスト"
```

**Discord 画像デモ**

この方法なら、グローバル設定を書き換えずにすばやく他のボットへ切り替えられます。

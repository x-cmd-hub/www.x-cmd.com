---
url: /ja/mod/feishu/cookbook-1.md
---

# x feishu - Feishu グループボットでメッセージを送る

## 設定を初期化して Webhook URL を設定する

Feishu グループボットでメッセージを送るには、まず Webhook URL を取得します。次の手順で進めてください:

::::ol
:::li ボットを追加する
Feishu グループの右上にある "..." ボタンを押します
:::

:::li ボットを追加するを選ぶ
「ボットを追加する」を選びます
:::

:::li カスタムボットを選ぶ
「カスタムボット」を選びます
:::

:::li 作成して URL を取得する
作成に成功したら、ボットの詳細ページに webhook URL が見つかります（`v3` 版のボットを選んでください）
:::
::::

Webhook URL を取得したら、`init` コマンドで指定の場所に webhook URL を貼り付ければ、初期化の設定をかんたんに終えられます。

```sh
x feishu init
```

**image demo**

さらに、次のコマンドを実行して Webhook URL を追加することもできます:

```sh
x feishu --cfg webhook=<webhook_URL>
```

## シンプルなテキストメッセージを送る

設定の初期化が終われば、メッセージの種類と内容を指定するだけで、グループのチャットにメッセージを送れます。

```sh
x feishu send --text "x-cmd new version released successfully"
```

**image demo**

## リッチテキストメッセージを送る

Feishu のボットは、テキストや画像、リンクなどを含むリッチテキストメッセージを送信できます。

```sh
x feishu send --richtext \
   --title "Demo of feishu"  \
   --text "Welcome to x-cmd's website for details." \
   --url "website" "https://x-cmd.com/mod/feishu"
```

**image demo**

## 画像メッセージを送る

画像メッセージは `image_key` で送れます。`image_key` は Feishu の画像アップロード API から取得します。

```sh
x feishu send --image --image_key <image_key>
```

**image demo**

## グループカードメッセージを送る

Feishu のグループにグループカードを共有できます。

```sh
x feishu send --share_chat --chat_id <chat_id>
```

**image demo**

## 別のグループボットでメッセージを送る

`x feishu` は必要に応じて送信に使うグループボットを選べます。

### `--webhook` パラメータを使う

一時的に別のグループボットの Webhook URL を使いたいときは、`--webhook` パラメータを使います。

```sh
x feishu send --text --webhook <webhook> "A test"
```

**image demo**

### 設定ファイルのプロファイルを使う

さらに、設定ファイルで複数のグループボットを管理することもできます。
まず `xbot` という名前のプロファイルを作り、指定した `<webhook>` をこのプロファイルに保存します:

```sh
x feishu --cfg set --profile xbot webhook=<webhook>
```

そして、`xbot` プロファイルに設定された Webhook URL を使ってメッセージを送れます:

```sh
# `:` の接頭辞は使うプロファイルを指定します
x feishu :xbot send --text "A test"
```

**image demo**

この方法なら、グローバル設定を変更せずに他のボットへすばやく切り替えられます。

::: warning
`/image/mod/feishu.*.webp` はすべて実際の画像パスとファイル名に置き換えることを忘れずに。
:::

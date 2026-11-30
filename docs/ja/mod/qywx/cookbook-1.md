---
url: /ja/mod/qywx/cookbook-1.md
---

# x qywx - グループボットでメッセージを送る

## 初期設定: Webhook URL の設定

グループボットでメッセージを送るには、まず Webhook URL を取得する必要があります。次の手順で進めてください:

::::ul
:::li ボットを追加
WeCom のグループチャットで、右上の「...」ボタンを押します
:::

:::li グループボットの追加を選ぶ
「グループボットを追加」を選択します
:::

:::li Webhook URL を取得
作成に成功したら、ボットの詳細ページで Webhook URL を確認できます
:::
::::

Webhook URL を取得したら、`init` コマンドを実行して、指定の場所に Webhook URL を貼り付ければ、初期設定がすぐ終わります。

```sh
x qywx init
```

![x qywx init](/ja/image/mod/qywx.init.webp)

::: tip
次のコマンドを実行して Webhook URL を追加することもできます
:::

あるいは、次のコマンドで Webhook URL を追加できます:

```sh
x qywx --cfg webhook=<webhook_URL>
```

## シンプルなテキストメッセージを送る

初期設定が終われば、メッセージの種類と内容を指定するだけでグループチャットに送れます。

```sh
x qywx send --text "x-cmd 新しいバージョンを公開しました"
```

![x qywx send --text](/ja/image/mod/qywx.1_1.webp)
![text](/ja/image/mod/qywx.1_2.webp)

## Markdown メッセージを送る

メッセージをより整形して送りたいときは、Markdown 形式を使えます。

```sh
x qywx send --markdown '## ✅  x-cmd new version v1.0.0 released successfully <@all>
Users who have installed **x-cmd**, quickly upgrade using `x upgrade`!
>Website: [https://x-cmd.com](https://x-cmd.com)
>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)'
```

![x qywx send --markdown](/ja/image/mod/qywx.2_1.webp)
![markdown](/ja/image/mod/qywx.2_2.webp)

## リッチテキストメッセージを送る

画像やリンクを含むリッチテキストメッセージを送りたいときは、次のコマンドを使います:

```sh
x qywx send --richtext \
   --title "qywx のデモ"  \
   --url "https://x-cmd.com/mod/qywx" \
   --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
   --description "詳細は x-cmd の公式サイトをご覧ください。"
```

![x qywx send --richtext](/ja/image/mod/qywx.3_1.webp)
![richtext](/ja/image/mod/qywx.3_2.webp)

## 別のグループボットでメッセージを送る

`x qywx` は必要に応じて別のグループボットを使ってメッセージを送れます。

### `--webhook` パラメータを使う

一時的に別のグループボットの Webhook URL を使いたいときは、`--webhook` パラメータを使います。

```sh
x qywx send --text --webhook <webhook> "テスト"
```

![x qywx send --webhook](/ja/image/mod/qywx.4_1.webp)

### 設定プロファイルを使う

さらに、複数のグループボットは設定プロファイルで管理できます。
まず xbot という名前の Profile を作り、任意の `<webhook>` をこの Profile に保存します:

```sh
x qywx --cfg set --profile xbot webhook=<webhook>
```

あとは `xbot` Profile に設定した Webhook URL を使ってメッセージを送れます:

```sh
# `:` の接頭辞は、使用する Profile を指定するために使います
x qywx :xbot send --text "テスト"
```

![x qywx :xbot](/ja/image/mod/qywx.5_1.webp)
![xbot](/ja/image/mod/qywx.5_2.webp)

この方法なら、グローバル設定を書き換えずに、別のボットへすばやく切り替えられます。

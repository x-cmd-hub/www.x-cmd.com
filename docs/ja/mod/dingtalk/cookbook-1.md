---
url: /ja/mod/dingtalk/cookbook-1.md
---

# x dingtalk - DingTalk グループボットでメッセージを送る

## 設定を初期化して Webhook URL を設定する

DingTalk グループボットでメッセージを送るには、まず Webhook URL を取得する必要があります。次の手順で進めてください:

::::ul
:::li ボットを追加する
DingTalk グループで、右上隅の "..." ボタンをクリックします
:::

:::li スマートグループアシスタントを選ぶ
"スマートグループアシスタント" -> "ボットを追加" を選びます
:::

:::li カスタムボットを作成する
"カスタムボット" を選び、指示に従って作成を完了します。作成に成功したら、ボットの詳細ページに Webhook URL があります
:::
::::

Webhook URL を取得したら、`init` コマンドで指定の位置に貼り付ければ、初期化の設定をすばやく終えられます。

```sh
x dingtalk init
```

**画像デモ**

あるいは、次のコマンドを実行して Webhook URL を追加することもできます:

```sh
x dingtalk --cfg webhook=<webhook_URL>
```

## シンプルなテキストメッセージを送る

初期化の設定が終われば、メッセージの種類と内容を指定するだけで、グループチャットにメッセージを送れます。

```sh
x dingtalk send --text "x-cmd 新しいバージョンを無事にリリースしました"
```

**画像デモ**

## Markdown メッセージを送る

メッセージをより整った形で送りたいときは、Markdown 形式が使えます。

```sh
x dingtalk send --markdown --title "x-cmd 新しいバージョン" "## ✅ x-cmd 新バージョン v1.0.0 をリリースしました <at>all</at>\n**x-cmd** をインストール済みの方は、`x upgrade` ですぐ更新しましょう！\n>公式サイト: [https://x-cmd.com](https://x-cmd.com)\n>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)"
```

::: warning
注意: DingTalk の Markdown 記法は他のプラットフォームとは多少異なることがあります。`@all` は `<at>all</at>` のような記法を使う必要があります。
:::

**画像デモ**

## リンクメッセージを送る

DingTalk はリンクメッセージにも対応しており、関連リソースへのアクセスが速くなります。

```sh
x dingtalk send --link \
  --title "x-cmd 公式サイト" \
  --url "https://x-cmd.com" \
  --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
  --text "x-cmd 公式サイトへようこそ！"
```

**画像デモ**

## リッチテキストメッセージを送る (ActionCard)

DingTalk のリッチテキストメッセージは ActionCard の形式で表示されることが多く、ボタンなどのインタラクティブな要素を含められます。

```sh
x dingtalk send --sing_action \
  --title "x-cmd 新しいバージョン" \
  --text "x-cmd の新しいバージョンをリリースしました。今すぐ更新しましょう！" \
  --btn "詳細を見る" "https://x-cmd.com"
```

::: tip
ここではボタンの 1 つだけを持つ ActionCard を例にしています。`--multi_action` を使えば、ボタンを複数持つ ActionCard も送れます。
:::

**画像デモ**

## 異なるグループボットでメッセージを送る

`x dingtalk` は `x qywx` と同様に、異なるグループボットでメッセージを送ることもできます。`--webhook` パラメータで一時的に Webhook URL を指定するか、設定ファイルで複数のボットを管理してください。（設定ファイル部分は qywx と同じなので、qywx の章を参照するとよいです。）

以上の手順を踏めば、`x dingtalk` を使って DingTalk グループにさまざまな種類のメッセージをすばやく送れます。例の画像パスは、実際に有効な画像リンクに置き換えることを忘れないでください。

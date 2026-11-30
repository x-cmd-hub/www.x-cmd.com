---
url: /ja/mod/deepseek/cookbook-1.md
---

# x deepseek - コマンドラインから DeepSeek AI サービスを統合する

## DeepSeek の API KEY を取得する

新規ユーザー向けに、`DeepSeek` は AI サービスを試せるよう `10` RMB 分の無料 API クォータを用意しています。

::: tip
DeepSeek アカウントに登録してログインすると、https://platform.deepseek.com/api_keys で API Key を取得できます
:::

`DeepSeek` アカウントに登録してログインすると、`DeepSeek API Key` は [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) で取得できます。

手順は次のとおりです:

::::ol
:::li API Keys のページを開く
[https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) のウェブページを開きます
:::

:::li 新しい API Key を作成する
左メニューの `API keys` をクリック -> `Create new API key` ボタンをクリックします
![deepseek.api_key_1.webp](/ja/image/mod/deepseek.api_key_1.webp)
:::

:::li 名前を入れて作成する
ポップアップフォームの `Name` に入力 -> `Create API key` ボタンをクリックします
![deepseek.api_key_2.webp](/ja/image/mod/deepseek.api_key_2.webp)
:::

:::li API Key をコピーする
作成に成功したら `Copy` ボタンをクリックして `API keys` をクリップボードにコピーします
![deepseek.api_key_3.webp](/ja/image/mod/deepseek.api_key_3.webp)
:::
::::

::: warning
API Key は大切に保管して、漏らさないように注意してください
:::

## x-cmd の deepseek 設定を初期化する

`x-cmd` は `DeepSeek` サービスを設定し、`DeepSeek` の `AI` 機能をコマンドラインから直接使えるようにする便利なコマンドを用意しています。

次のコマンドを実行すれば、設定はすぐに完了します:

```sh
x deepseek init
```

![init.webp](/ja/image/mod/deepseek.init.webp)

このコマンドを実行すると、TUI の設定画面が表示されます。その画面では、取得した `DeepSeek API Key` を指定された位置に貼り付け、`execute` に移動して Enter キーを押すだけで初期設定が完了します。

## DeepSeek AI サービスを使う

`x-cmd` は、コマンドラインで `DeepSeek` の `AI` サービスを使うための `@ds` コマンドを用意しています。

::::ul
:::li すぐにヘルプと答えを得る
```sh
@ds "コマンド 1 つ: ファイル所有者を変更する"
```
![deepseek.chat_1](/ja/image/mod/deepseek.chat_1.en.webp)
:::

:::li コードファイルを読み解かせる
```sh
@ds -f ./code.py "このコードに問題がないか確認して"
```
![deepseek.chat_2](/ja/image/mod/deepseek.chat_2.en.webp)
:::

:::li コマンドの実行結果を分析する
```sh
jq --help | @ds
jq --help | @ds "JSON ファイルから特定フィールドの値を抽出するには"
```
![deepseek.chat_3](/ja/image/mod/deepseek.chat_3.en.webp)
:::
::::

上の方法なら `DeepSeek AI` を自分のワークフローに組み込めるので、開発作業のどこででも `DeepSeek AI` を活用できます。

---

[その他] deepseek モジュールについてもっと知りたい場合は、x-cmd の公式サイト - x-cmd.com/mod/deepseek を訪ねてください

---
url: /ja/mod/theme/cookbook-1.md
---

<Terminal demo="/cookbook/mod/theme.1.en.json" size="large" />

# x theme (1) - ターミナルを自分らしく装飾する

## ターミナルテーマの対話的プレビュー

`x theme` モジュールは、コマンドラインのプロンプトの表示スタイルや `x-cmd` の対話的部品の配色を調整でき、ターミナルを見やすく自分らしく仕上げてくれます。

次のコマンドを実行するだけで対話式の APP が開き、異なるターミナルテーマを直感的に見て回って試せます:

```sh
x theme
```

![x theme](/ja/image/mod/theme.1_1.webp)

- 対話式の APP では、テーマを便利に選んで調整できます:
    - **上半分**にはテーマ一覧が表示されます:
        - **一番左**はテーマのカテゴリで、`cvus`、`scv` など;
        - **中央**はコンポーネントの組み合わせで、簡潔なスタイルの `el`、ダークスタイルの `dracula` など;
        - **一番右**は配色で、`blue-1`、`orange-2` など。
    - **下半分**には選択中のテーマのリアルタイムプレビューが表示され、適用する前に試せます。

## 現在使っているテーマを見る

テーマの名前は `<component_scheme/color_scheme>` の形式に従います。`el/1`、`el/blue-2` などが例です。

`el` はコンポーネントの組み合わせ、`blue` は青を基調とする配色、`1` は明るい色、`2` は暗い色を表します。

```sh
x theme current
```

![x theme current](/ja/image/mod/theme.1_2.webp)

## テーマを設定する

`x theme` モジュールには `120+` の組み込みテーマがあります。`x theme ls -a` コマンドですべての利用可能なテーマをすばやく確認できます。

ターミナルのテーマを変えたいときは、`x theme use` コマンドでグローバルな環境に新しいテーマを適用します:

::::ul
::: li テーマ `el` を適用する

```sh
x theme use el
```

:::
::: li テーマ `dracula/orange-1` を適用する

```sh
x theme use dracula/orange-1
```

:::
::: li ランダムテーマモード

```sh
x theme use random
```

:::
::::

![x theme use random](/ja/image/mod/theme.1_3.webp)

::: tip
上で挙げた `random` はランダムテーマモードです。新しい shell セッションを開くたびに別のテーマを自動で選ぶので、ターミナルの見た目が新鮮に保たれます。（ Easter egg 的なテーマです~）
:::

---
[詳細] theme モジュールについてもっと知りたい場合は、x-cmd 公式サイト - x-cmd.com/mod/theme を訪れてください

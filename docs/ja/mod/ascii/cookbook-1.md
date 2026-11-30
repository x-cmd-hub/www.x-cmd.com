---
url: /ja/mod/ascii/cookbook-1.md
---

# x ascii - ASCII アートとツール

`x ascii` モジュールは、ASCII まわりの作業のための一連のコマンドを用意しています。ASCII コード表を調べる、ASCII アート文字を作る、画像を ASCII アートに変換する、ASCII の折れ線グラフを描く、Mermaid の図をレンダリングする、ASCII 花火を再現する、といった処理ができます。

## ASCII コード表を調べる

`table` サブコマンドで ASCII コード表を調べられます。出力形式は複数から選べ、必要な文字範囲で絞り込むこともできます。

::::ul
::: li ASCII コード表を CSV で出力する

```bash
# ASCII コード表を CSV 形式で出力する
x ascii table --csv
```

:::
::: li 小文字のコードを一覧する

```bash
# すべての小文字の ASCII コードを一覧する
x ascii table lower
```

:::
::: li Ctrl-A を調べる

```bash
# Ctrl-A の ASCII コードを返す
x ascii table ^A
```

:::
::: li `0x11` を調べる

```bash
# 0x11 の ASCII コードを返す
x ascii table 0x11
```

:::
::::

## ASCII アート文字を作る

`cfonts`（または `cfont`）サブコマンドは、テキストを ASCII アートに変えます。フォントや色、背景、文字の揃え方は自由に指定できます。

::::ul
::: li `x-cmd` を ASCII アートにする

```bash
# "x-cmd" という文字列を ASCII アートに変換する
x ascii cfont x-cmd
```

:::
::: li グラデーション `red,blue`

```bash
# "x-cmd" を赤から青へのグラデーションの ASCII アートに変換する
x ascii cfont x-cmd -g red,blue
```

:::
::: li 赤い背景、中央揃え

```bash
# "x-cmd" を赤い背景・中央揃えの ASCII アートに変換する
x ascii cfont x-cmd -a center -b red
```

:::
::::

## 画像を ASCII アートに変換する

`imagec` サブコマンドは `ascii-image-converter` を使って画像を ASCII アートに変換します。画像ファイルのパスを引数として渡してください。

::::ul
::: li 画像を ASCII アートにする

```bash
# 画像を ASCII アートに変換する (<image_path> は自分のパスに置き換える)
x ascii imagec <image_path>
```

:::
::::

::: tip
`<image_path>` は実際の画像ファイルのパスに置き換えてください。PNG、JPG、GIF などの一般的な形式に対応しています。
:::

## ASCII の折れ線グラフを描く

`graph` サブコマンドは入力データをもとに ASCII の折れ線グラフを描きます。入力データは通常、`seq` コマンドで作ったような値の列です。

::::ul
::: li シンプルな ASCII 折れ線グラフ

```bash
# シンプルな ASCII 折れ線グラフを描く
seq 1 10 | x ascii graph
```

:::
::::

## Mermaid の図をレンダリングする

`mermaid` サブコマンドは、ターミナルで Mermaid の図をレンダリングできます。入力として Mermaid のコードを渡してください。

::: tip
Mermaid のコードは通常、コマンドにパイプで渡します。例:
```bash
echo 'graph TD; A-->B;' | x ascii mermaid
```
:::

## ASCII 花火を再現する

`firework` サブコマンドは `firework-rs` をダウンロードして実行し、ASCII の花火を再現します。別の効果を選べます。

::::ul
::: li 花火のデモ 1

```bash
# デモ 1 を使って ASCII の花火を表示する
x ascii firework -d 1
```

:::
::::

::: warning
花火プログラムを終了するには `esc` を押します
:::

## まとめ

`x ascii` モジュールは、さまざまな ASCII アート作品をかんたんに作成・処理するための豊富なツールを備えています。シンプルな ASCII コードの参照から複雑な画像の変換、花火の再現まで、便利なコマンドラインインターフェースを備えています。

詳しくは [https://x-cmd.com/mod/ascii](https://x-cmd.com/mod/ascii) をご覧ください。

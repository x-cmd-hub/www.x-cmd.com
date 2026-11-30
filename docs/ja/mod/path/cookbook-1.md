---
url: /ja/mod/path/cookbook-1.md
---

<Terminal demo="/cookbook/mod/path.en.json" size="large" />

# x path - PATH 変数を扱う

## PATH のディレクトリを対話式に見る

`x path` コマンドを実行すると、**x-cmd** は PATH から取り込まれたディレクトリやさらに詳しい情報を確認できる対話式の画面を用意します。

```sh
x path
```

![x path](/ja/image/mod/path.1_1.webp)

対話式の画面では、左の列に PATH から取り込まれたディレクトリが、右の列にそれらのディレクトリに含まれる実行ファイルが表示されます。実行ファイルの情報をさらに詳しく見ることもできます。

::: tip
項目を選んで Enter キーを押すと、選んだディレクトリへの移動や、選んだディレクトリを PATH から取り除くなど、次の操作を選べるメニューが x-cmd から表示されます。
:::

## rm サブコマンドで PATH からディレクトリを削除する

`x path` が作用するのは現在のセッション環境の PATH 変数だけで、グローバル環境の PATH 変数には影響しません。

たとえば、現在のセッション環境で PATH 変数から取り込まれた `/opt/homebrew/bin` ディレクトリを削除するには:

```sh
x path rm /opt/homebrew/bin
```

## uniq サブコマンドで PATH から重複したディレクトリを削除する

PATH に同じディレクトリが複数あるとき、`x path rm <dir>` コマンドは PATH からそのディレクトリのすべてのインスタンスを削除します。

重複したディレクトリを取り除きたい場合は、`x path uniq` コマンド実行ですぐに重複を整理できます。

```sh
x path uniq
```

::: info
x path uniq は PATH から重複したディレクトリをすばやく取り除き、PATH をきれいに保ちます
:::

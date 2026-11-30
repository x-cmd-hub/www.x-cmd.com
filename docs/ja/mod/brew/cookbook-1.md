---
url: /ja/mod/brew/cookbook-1.md
---

<Terminal demo="/cookbook/mod/brew.1.cn.json" size="large" />

# x brew (1) - 対話式 UI とミラー管理

## 対話式のソフトウェア検索

`x brew` を実行すると、**x-cmd** は対話式の `fzf` アプリを開き、さまざまなソフトウェアツールやインストール情報を検索できます。

```sh
x brew
```

![x brew](/ja/image/mod/brew.1_1.webp)

対話式アプリでは、左の列にソフトウェアツールのパッケージ名が、右のパネルにバージョンや依存関係といったインストール情報が表示されます。

## Homebrew のミラーソースを変更する

`x brew` は `$HOMEBREW_PREFIX/etc/homebrew/brew.env` を使って `Homebrew` のダウンロード元を設定します。

次のコマンドで `Homebrew` のダウンロード元を Tsinghua のミラーに変更します:

```sh
x brew mirror set tuna
```

このほか、`x brew` は Alibaba Cloud や USTC などのミラーにも切り替えられます。`x brew mirror ls` を実行すると一覧を確認できます。

## よく使うコマンド

::::ul
:::li パッケージをインストールする
```sh
x brew install node
```
:::

:::li パッケージを検索する
```sh
x brew search python
```
:::

:::li インストール済みパッケージを一覧する
```sh
x brew list
```
:::

:::li すべてを更新する
```sh
x brew upgrade all
```
:::
::::

::: tip
macOS で Homebrew のダウンロードが遅い？ `x brew mirror set tuna` で Tsinghua ミラーに切り替えてみてください！
:::

---
[もっと見る] brew モジュールについて詳しくは x-cmd の公式サイトへ – x-cmd.com/mod/brew

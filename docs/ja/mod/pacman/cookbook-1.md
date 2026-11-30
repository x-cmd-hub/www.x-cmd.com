---
url: /ja/mod/pacman/cookbook-1.md
---

# x pacman - 対話式のソフトウェア検索と管理、ワンクリックのミラー切り替え

## 対話式のソフトウェア検索ツール

`pacman` は Arch Linux とその派生ディストリビューション（Manjaro、EndeavourOS、ArcoLinux など）のパッケージマネージャで、ソフトウェアのインストール、アップグレード、管理に使われます。バイナリパッケージでもローカルでビルドした AUR パッケージでも（AUR ヘルパーを使って）扱えます。

ソフトウェアの検索と管理を効率よく行うために、`x pacman` は `fzf` をベースにした対話式の画面を用意しています。さまざまなソフトウェアツールと、そのインストール情報をすばやく探して確認できます。

::: tip
環境に `fzf` が入っていない場合でも、`x pacman` を実行すると `x-cmd` が自動的に `fzf` をダウンロードして起動します。事前に `fzf` を入れておく必要はありません
:::

```sh
x pacman
```

![x pacman](/ja/image/mod/pacman.1_1.webp)

![x pacman](/ja/image/mod/pacman.1_2.webp)

対話式の画面では、ファズィ検索でソフトウェアツールを探せます:

::::ul
:::li 左側のウィンドウ
ソフトウェアツールのパッケージ名を表示します
:::

:::li 右側のウィンドウ
バージョンや依存関係など、ソフトウェアツールの関連情報を表示します
:::

:::li 次のステップ
ソフトウェアを選んで Enter キーを押すと、インストールや削除など次の操作をすぐ選べるメニューが表示されます
:::
::::

この対話式の操作なら、複雑な pacman のコマンドを覚えずに、システムのソフトウェアパッケージを効率よく探して管理できます。

## pacman のミラーをすばやく切り替える

pacman は既定でシステムに設定されたミラーソースを使いますが、地域によってミラーの速さや安定性が異なります。

ダウンロードを速く安定したものにするには、次のコマンドでミラーソースを切り替えます。たとえば pacman のミラーソースを Tsinghua University Mirror（TUNA）に設定するなら:

```sh
x pacman mirror set tuna
```

![x pacman](/ja/image/mod/pacman.1_3.webp)

上のコマンドを実行すると、`x pacman` は設定ファイル `/etc/pacman.d/mirrorlist` を自動的に更新し、**パッケージデータベースを更新**します。

さらに `x pacman` は Alibaba Cloud や University of Science and Technology of China（USTC）など複数のミラーソースに対応しています。`x pacman mirror ls` を実行すると、使えるミラーソースがすべて一覧表示されます。

::: tip
`x pacman mirror ls` で使えるミラーソースをすべて確認できます
:::

---
[詳細] pacman モジュールをもっと知りたい場合は、x-cmd の公式サイト x-cmd.com/mod/pacman をご覧ください

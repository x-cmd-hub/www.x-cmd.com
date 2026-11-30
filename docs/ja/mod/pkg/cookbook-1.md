---
url: /ja/mod/pkg/cookbook-1.md
---

# x pkg - コマンドラインツールのダウンロードと管理

コマンドラインツールの導入に悩んでいませんか。複雑なパッケージマネージャを使いたくない必要もありません。`x pkg` はそのためにあります。500 以上の厳選されたツールが root 権限なしで導入でき、ワンクリックでインストールしてすぐに使えます。

## クイックスタート

ツールは 1 行のコマンドで導入できます:

```sh
x pkg install jq       # jq を導入する
x pkg install fzf     # fzf を導入する
x pkg install bat     # bat を導入する
```

## 3 つの使い方

`x pkg` は柔軟な使い方を用意しています:

::::ul
:::li そのまま実行
インストール不要、そのまま呼び出せる、環境を汚さない
```sh
x jq '.foo' data.json
```
:::

:::li セッションで使う
いまのシェルセッションで使える
```sh
x pkg try jq
jq '.foo' data.json
```
:::

:::li グローバルに導入
PATH に永続的に追加され、すべてのシェルで使える
```sh
x pkg use jq
jq '.foo' data.json
```
:::
::::

## ツールの検索

欲しいツールがあるかどうか自信がない? まず検索しましょう:

```sh
x pkg search json      # JSON 関連のツールを探す
x pkg search git       # Git 関連のツールを探す
x pkg ls               # 使えるツールをすべて一覧表示する
```

## ツールの管理

導入済みツールの管理も簡単です:

```sh
x pkg ls installed     # 導入済みのツールを見る
x pkg rm <tool>        # ツールをアンインストールする
x pkg upgrade          # ツールを更新する
```

## ツールのカテゴリ

`x pkg` はよく使われるさまざまなツールを集めてあります:

*   **開発ツール**: git, docker, kubectl
*   **テキスト処理**: jq, yq, fzf, bat
*   **システムツール**: htop, btop, curl, wget
*   **ネットワークツール**: httpie, curlie

::: tip
すべてのツールはテストと最適化がなされており、異なるプラットフォームでも安定して動作します。依存関係の問題を気にする必要はありません!
:::

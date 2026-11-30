---
url: /ja/mod/git/cookbook-1.md
---

# x git - Git コマンド拡張ツール

開発者として毎日 Git を使っていますか？ `x git` はネイティブの Git に実用的な機能をひとまとめに追加し、Git のワークフローをより効率良くします。

## クイックスタート

```sh
x git status          # status を表示
x git br              # ブランチを表示
x git lg              # コミット履歴を表示
```

## よく使う操作の拡張

退屈な Git 操作とはお別れです:

::::ul
:::li `x git undo`
直前の操作（ステージングでもコミットでも）を簡単に取り消してロールバック
:::

:::li `x git recent`
最近使ったブランチを表示してすばやく切り替え
:::

:::li `x git clean`
追跡されていないファイルを、対話的に選択して削除
:::
::::

## 対話的な操作

fzf による対話的な選択:

```sh
x git add -p          # 対話的にステージ
x git br fz           # 対話的にブランチを選択
x git checkout fz     # 対話的に checkout
```

## コミットテンプレート

テンプレートから始めてコミットメッセージを統一します:

```sh
x git commit          # テンプレートでコミット
x git cm "fix: bug"   # すばやくコミット
```

## 拡張ログ

より直感的なコミット履歴:

```sh
x git lg
```

## エイリアス一覧

| コマンド | 説明 |
|----------|------|
| `x git st` | status |
| `x git br` | branch |
| `x git co` | checkout |
| `x git lg` | 拡張ログ |

::: tip
`x git` はネイティブの Git コマンドと完全に互換があります。拡張機能とネイティブのコマンド、どちらを使うか自由に選べます。
:::

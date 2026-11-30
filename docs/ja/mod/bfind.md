---
url: /ja/mod/bfind.md
---
# x bfind

x find と同じ剪枝ルールを共有する幅優先探索。浅い結果から先に返すため、段階的な探索に最適です


::: tip
x find と同じ 3 次元剪枝モデルを共有する: (1) 隠しディレクトリ、(2) プロジェクトノイズ、(3) HOME プラットフォームディレクトリ。詳細は x find --help を参照。
:::

::: tip
デフォルトの深さは 3。より深く探すには --depth を使う。git プロジェクトでは git ls-files と git grep の利用を推奨する。
:::


## 使用例

現在のディレクトリを BFS で検索（デフォルト 3 階層）

```sh
x bfind .
```

5 階層の検索

```sh
x bfind --depth 5 .
```

すべての結果を表示する

```sh
x bfind --all .
```

vendor と target を除外して .go ファイルを探す

```sh
x bfind --prune vendor:target -- . -name "*.go"
```

HOME を探して、HOME の剪枝を無効にする

```sh
x bfind --no-homeprune ~
```

3 つの次元すべてを無効にし、raw find と同じ（BFS モード）

```sh
x bfind --unhide-all --reset-prune --no-homeprune -- .
```

find の DFS 出力を BFS 順に変換する

```sh
find . -name "*.go" | x bfind --dfs2bfs
```

x find の結果を深さ順に並べ替える

```sh
x find . -type f | x bfind --dfs2bfs
```

grep で一致したファイルを浅い順に一覧する

```sh
grep -rl "TODO" . | x bfind --dfs2bfs
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x bfind --dfs2bfs](/ja/mod/bfind/--dfs2bfs.md) | stdin の DFS パスを BFS 順に並べ替える |

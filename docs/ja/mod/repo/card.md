---
url: /ja/mod/repo/card.md
---
# x repo card

リポジトリスコアカードを出力: GraphQL 1 回（エイリアス付き検索カウント 24 件と全期間合計を含む）+ REST /stats/commit_activity 1 回、既定は --auto（TTY なら表、パイプなら YAML）、API のみで動作しローカルクローンには触れません


::: tip
`--verbose` は `x repo loc` に委譲します。TTY ではスコアカードの後ろに同じ表を追加し、YAML では `loc:` / `locTotal:` / `locPath:` を追加します（card 自身の `total:` と衝突しないよう改名済み）。この指定なしでは card は API のみで動作し、ディスクには一切触れません。
:::

::: tip
ローカルクローンへの依存はありません。head / lastCommit / コミット数はすべて GitHub API から取得するため、まだ clone していないリポジトリでもカードは動作します。事前に `x repo <id>` を実行する必要はありません。
:::

::: tip
パイプやリダイレクトの出力は生の YAML です。これらのスカラー項目については YAML 1.2 は JSON の上位集合なので、後段での `yq` による抽出ができます。例: `x repo card x-cmd/install | yq '.popularity'`
:::

::: tip
YAML のセクション: `about:`（説明 / ライセンス / ホームページ / head / 最新バージョン / 収集時刻）、`timeline:`（作成日 / 最終コミット / 最新リリース日）、`popularity:`（star / watcher / fork / release / contributor / pullRequest / issue）、`language:` + `totalLine`（linguist のバイト数）、`recent:`（過去 30日 / 60日 / 90日 / 180日 / 360日 / 720日 ウィンドウの release / マージ済み PR / オープン PR / クローズ済み issue / オープン issue / commit 数）、`total:`（同じ 6 指標のリポジトリ全履歴分）。
:::

::: tip
**ウィンドウ指標の読み方**: `mergedPR` / `openPR` / `closedIssue` / `openIssue` はいずれも **作成時刻**（`created:>since`）で絞り込みます。一方、オープン／マージ済み／クローズ済みは **クエリ実行時** の状態であって、ウィンドウ末尾のスナップショットではありません。したがって `last180d openPR: 47` は「過去 180 日間に作成された PR のうち、いまもオープンなものが 47 件」を意味し、「180 日前にオープンな PR が 47 件あった」という意味ではありません。帰結として、`openPR` / `openIssue` は流量ではなく滞留を示し、ウィンドウが長いほど単調に増加して現在のオープン総数（`total:` の行）に収束します。また `mergedPR + openPR + クローズ未マージ = そのウィンドウで作成された PR 数` で、三者は互いに排他的ですが OTHER を網羅はしません。
:::

::: tip
**GitHub 認証**: card は安定した動作のためにトークンが必要です（匿名の GraphQL は 1 時間 60 リクエストに制限されます）。トークンの解決順は `gh auth token`、`$GH_TOKEN`、`GITHUB_TOKEN` です。
:::


## 使用例

基本: 既定の --auto は TTY で色付き表、パイプ/リダイレクトで YAML（固定 6 ウィンドウ＋合計行）を表示します

```sh
x repo card jqlang/jq
```

行数付き: x repo loc の結果を追加します（ディスクに触れる唯一の経路）

```sh
x repo card --verbose jqlang/jq
```

yq で popularity セクションを取り出す

```sh
x repo card x-cmd/install | yq '.popularity'
```

YAML として保存: --yml で生の出力を固定し、リダイレクトでファイルに落とし後続ツールに渡します

```sh
x repo card --yml x-cmd/install > card.yml
```

## 使用方法

```sh
x repo card [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--days` |  | N 日分の統計ウィンドウを 1 つ追加します（既定 90。30/60/180/360/720 のウィンドウは常にあり、重複値はまとめられます） |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--tty` | 色付きテーブルでの出力を強制する |
| `--yml` | 生の YAML での出力を強制する |
| `--auto` | 出力形式を自動選択（既定。TTY なら --tty、パイプ/リダイレクトなら --yml） |
| `--verbose`, `-v` | x repo loc の行数を追加します（リポジトリをクローン/更新。card でディスクに触れる唯一の経路） |
| `-h` | card のヘルプを表示 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x repo card id](#x-repo-card-id) | リポジトリ id（例: x-cmd/install）。owner/repo、gh/owner/repo、github.com/owner/repo に対応し、末尾の @wtname は取り除かれます |


### x repo card id

リポジトリ id（例: x-cmd/install）。owner/repo、gh/owner/repo、github.com/owner/repo に対応し、末尾の @wtname は取り除かれます


- **使用方法**:

```sh
x repo card id
```
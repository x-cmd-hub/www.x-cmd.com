---
url: /ja/mod/repo.md
---
# x repo

AI エージェント向けにコードリポジトリのクローン経路を一元化する（既定 ~/.x-repo/&lt;provider&gt;/&lt;owner&gt;/&lt;name&gt;、エージェント間で共有）


::: tip
ユーザーが別途指定しない限り、また既存の慣習がある場合は、新しいクローンは標準レイアウトに配置してください。これによりエージェント間での再利用、`x repo` からの探索、将来の同期／共有キャッシュによる高速化が可能になります。
:::

::: tip
フォーマット指定子がない場合、対話ターミナルは csv アプリを開き、パイプやリダイレクトでは TSV を出力します。
:::

::: tip
bare はリモートの状態 (refs/remotes/origin/*)、worktree はローカルの状態 (refs/heads/*) を持ちます。update は前者に fetch してすべての worktree を fast-forward し、各ブランチをリモートへ push します。ローカル変更のある worktree があれば push 前に確認します（端末がない場合は push をスキップして報告します）。
:::

::: tip
tmux で開く: `x repo t <id>` または `x tmux repo <id>`。セッション名は `<provider>/<owner>/<name>`（github.com→gh, codeberg.org→cb, gitlab.com→gl, gitee.com→gt, bitbucket.org→bb）。
:::


## 使用例

デフォルト: 解決してからローカルリポジトリに移動し、なければクローンします

```sh
x repo x-bash/repo
```

例: クローン済みリポジトリをすべて一覧表示する

```sh
x repo ls
```

生のパス: provider/org/repo 形式、スクリプト処理向け

```sh
x repo ls --raw
```

TSV 形式: ヘッダー付き、パイプや awk に適しています

```sh
x repo ls --tsv
```

CSV 形式: 表計算ソフトやデータベースの取り込みに適しています

```sh
x repo ls --csv
```

owner/name をローカルパスに解決する（owner に sh、name に re を含む）

```sh
x repo which sh/re
```

which のファジーモード: 先頭の / は fuzzywhich を通ります

```sh
x repo which /sh/re
```

which の wt モード: @&lt;wtname&gt; は直接 worktree パスに解決されます（wtname はブランチ / タグ / SHA / エージェント名 / issue id を指定）

```sh
x repo which x-bash/repo@feat~auth
```

明示的な cd: デフォルトの x repo &lt;name&gt; と同じ意味

```sh
x repo cd x-bash/repo
```

fresh のショートカット: 解決してから fresh エディタで開く

```sh
x repo fe x-bash/repo
```

code のショートカット: 解決してから vscode で開く。なければクローンします

```sh
x repo c x-bash/repo
```

tmux のショートカット: セッション :gh/x-bash/repo を開く（なければ新規作成）

```sh
x repo t x-bash/repo
```

一括処理: 各 id を解決して順にクローンまたは更新します

```sh
x repo update x-bash/repo x-bash/brew
```

複数リポジトリのワークスペース準備: 各 id をクローンまたは更新し、../&lt;sibling&gt; 参照用に解決済みパスを表示します

```sh
x repo prepare x-bash/repo x-bash/wsl
```

リポジトリスコアカード: GraphQL 1 回（16 個のエイリアス付き検索カウントをまとめます）+ REST /stats/commit_activity 1 回、about/timeline/popularity/language/recent を出力、API のみで動作しローカルクローンには触れません

```sh
x repo card x-cmd/install
```

スコアカードと行数: カードの後ろに loc の CODE テーブルを追加します（リポジトリをクローン/更新）

```sh
x repo card --verbose jqlang/jq
```

行数: クローンまたは更新してから tokei で集計し、言語ごとの code/comments/blanks/files を code 順に並べます

```sh
x repo loc jqlang/jq
```

デフォルト形式: ブランチ feat/auth に worktree を作成またはアタッチします（存在しなければ HEAD から新規ブランチ、存在すればアタッチ）

```sh
x repo wt x-bash/repo feat/auth
```

リポジトリのすべての worktree を一覧表示（bare + 標準 wt + 追加分）

```sh
x repo wt ls x-bash/repo
```

安全な削除 (git worktree remove を使用。bare の worktrees/ レジストリも同期を維持)

```sh
x repo wt rm x-bash/repo feat/auth
```

wt パスの再利用: x repo which &lt;id&gt;@&lt;wtname&gt; は直接 worktree に解決されます

```sh
x repo which x-bash/repo@feat~auth
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x repo ls](/ja/mod/repo/ls.md) | クローン済みのコードリポジトリをすべて一覧表示する |
| [x repo which](/ja/mod/repo/which.md) | owner/name または provider/owner/name をローカルクローンのパスに解決する（先頭の / は fuzzywhich によるあいまい検索を使います） |
| [x repo cd](/ja/mod/repo/cd.md) | 解決してからローカルリポジトリのパスに移動します（なければクローン） |
| [x repo fresh](/ja/mod/repo/fresh.md) | 解決してから fresh エディタでローカルリポジトリを開く |
| [x repo code](/ja/mod/repo/code.md) | 解決してからローカルリポジトリを vscode で開く（なければクローン） |
| [x repo tmux](/ja/mod/repo/tmux.md) | 解決してから tmux セッションを開く（命名規則は x tmux repo に従う。tip を参照） |
| [x repo update](/ja/mod/repo/update.md) | 各 id を解決し、ローカルクローンがあればすべての worktree を更新して各ブランチをリモートへ push、なければクローンします。複数の id に対応 |
| [x repo prepare](/ja/mod/repo/prepare.md) | 複数リポジトリ向けのローカル作業領域を準備し、各 id をクローンまたは更新して解決済みパスを表示します |
| [x repo card](/ja/mod/repo/card.md) | リポジトリスコアカードを出力: GraphQL 1 回（エイリアス付き検索カウント 24 件と全期間合計を含む）+ REST /stats/commit_activity 1 回、既定は --auto（TTY なら表、パイプなら YAML）、API のみで動作しローカルクローンには触れません |
| [x repo starhistory](/ja/mod/repo/starhistory.md) | スター履歴の TSV (date	count) を TTY に出力し、~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv に追記します |
| [x repo pulse](/ja/mod/repo/pulse.md) | 53 個の歴史的なバケット日付（年次 10 + 月次 12 + 日次 31）に対する 9 列の指標スナップショット TSV (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) を TTY に出力し、~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv に追記します |
| [x repo init](/ja/mod/repo/init.md) | bare リポジトリを uninitialized から initialized に進めます。bare が無い場合は先に作成します（リモートが取得できれば clone、できなければローカルに作成）。最小の README を生成し、コミットして main へ push してから、デフォルトの worktree をアタッチします |
| [x repo rm](/ja/mod/repo/rm.md) | リポジトリを削除します：まず git worktree remove ですべての worktree を削除し、次に bare を削除します（危険 — bare がコミットの唯一のコピーを保持しています） |
| [x repo loc](/ja/mod/repo/loc.md) | ローカルクローンのコード行数を数える（tokei） |
| [x repo wt](/ja/mod/repo/wt.md) | worktree を管理: 作成またはアタッチ（デフォルト）、明示的に create、一覧（ls）、削除（rm）。worktree のみを扱う薄いラッパーで、fetch も merge も行いません |

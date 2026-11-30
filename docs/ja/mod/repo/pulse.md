---
url: /ja/mod/repo/pulse.md
---
# x repo pulse

53 個の歴史的なバケット日付（年次 10 + 月次 12 + 日次 31）に対する 9 列の指標スナップショット TSV (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) を TTY に出力し、~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv に追記します


::: tip
`x repo card` との違い: card はウィンドウ単位の増分（例: 過去 30 日に増えた PR 数）を出力し、pulse は歴史上の各時点のスナップショットを出力します。card = 差分、pulse = 時系列。
:::

::: tip
任意のリポジトリで動作します（所有者である必要はありません）。GraphQL は 6 回の往復（検索グループ 4 件 + メタデータ）に分割され、再構築は約 6 回の HTTP 呼び出しになります。追記モードでは今日の行だけを出力します。
:::

::: tip
現時点で `commit` 列は 0 のプレースホルダーです（/stats/commit_activity の取得は今回の整理で先送りされました）。別のストーリーで接続します。
:::

::: tip
ファイルが無い = 再構築モード、ファイルがある = 追記モード。同じ日付を再追記しても既存の行はそのまま残ります（重複排除）。
:::


## 使用例

初回実行: 再構築モードで、バケット日付 53 件のスナップショットを書き出します

```sh
x repo pulse x-bash/repo
```

以降の実行: 追記モードで、今日のスナップショットの行を 1 件追加します

```sh
x repo pulse x-bash/repo
```

他人のリポジトリでも動作します。スナップショットは search API の差分から導出されます

```sh
x repo pulse BurntSushi/ripgrep
```

## 使用方法

```sh
x repo pulse [FLAGS] [SUB_COMMAND]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-h` | pulse のヘルプを表示 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x repo pulse id](#x-repo-pulse-id) | リポジトリ id（例: x-cmd/install）。owner/repo、gh/owner/repo、github.com/owner/repo に対応し、末尾の @wtname は取り除かれます |


### x repo pulse id

リポジトリ id（例: x-cmd/install）。owner/repo、gh/owner/repo、github.com/owner/repo に対応し、末尾の @wtname は取り除かれます


- **使用方法**:

```sh
x repo pulse id
```
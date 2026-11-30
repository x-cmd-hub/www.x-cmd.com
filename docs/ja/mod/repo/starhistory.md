---
url: /ja/mod/repo/starhistory.md
---
# x repo starhistory

スター履歴の TSV (date	count) を TTY に出力し、~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv に追記します


::: tip
自分のリポジトリでは stargazers を全量走査し、starredAt の日付ごとにバケット分けして最大インデックスを取ることで全履歴を復元します。他人のリポジトリでは自動的にフォールバックし、現在の stargazer_count と今日の日付だけを記録します。以降の実行で時系列が積み上がります。
:::

::: tip
ファイルが無い = 再構築モード、ファイルがある = 追記モード（現在の stargazer_count を取得し今日の行を追加）。同じ日付に複数回追記した場合は最大値が残ります。
:::


## 使用例

初回実行: 再構築モードで stargazers を全量走査し、全履歴を TTY とファイルに書き込みます

```sh
x repo starhistory x-bash/repo
```

以降の実行: 追記モードで、今日の stargazer_count の行を 1 件追加します

```sh
x repo starhistory x-bash/repo
```

再構築を強制（既存ファイルを上書き）

```sh
x repo starhistory --rebuild x-bash/repo
```

## 使用方法

```sh
x repo starhistory [FLAGS] [SUB_COMMAND]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--rebuild` | stargazers の全量走査を強制してファイルを再構築します（~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv を上書き）。指定なしでは追記モード |
| `-h` | starhistory のヘルプを表示 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x repo starhistory id](#x-repo-starhistory-id) | リポジトリ id（例: x-cmd/install）。owner/repo、gh/owner/repo、github.com/owner/repo に対応し、末尾の @wtname は取り除かれます |


### x repo starhistory id

リポジトリ id（例: x-cmd/install）。owner/repo、gh/owner/repo、github.com/owner/repo に対応し、末尾の @wtname は取り除かれます


- **使用方法**:

```sh
x repo starhistory id
```
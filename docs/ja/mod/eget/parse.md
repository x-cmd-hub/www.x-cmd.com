---
url: /ja/mod/eget/parse.md
---
# x eget parse

stdin から生のリリース JSON を読み、asset ごとの行を出力する（stdin 専用のオペレーター）


::: tip 純粋なパイプ用オペレーター：stdin からリリース JSON（GitHub / GitLab / Codeberg）を読み、API 呼び出しは行わない。
入力は `x eget asset --json`、`x eget lsasset --json`、または `curl .../releases/<tag>` から得る。

3 つの形式：
  - `--tsv`  →  `name\turl\tsize\tdigest` 行（ヘッダー + asset ごとに 1 行）
  - `--json` →  release オブジェクトをそのまま出力（release-report envelope を除去）、`x eget classify` や jq の入力に
  - `--yml`  →  `{release-report: {collectedAt, release: ...}}` envelope、stat ツールでの集約用

既定の `auto`：stdout が tty の場合は `--tty`（ヘッダー付きテーブル）、それ以外は `--tsv`。
:::

::: tip
`x eget classify` と 2 つの基本オペレーターの組になる — `parse` が構造を取り出し、`classify` が各 asset にラベルを付ける。Release JSON が必要な下流をすべてカバーする。
:::


## 使用例

asset の JSON を 4 列 TSV に抽出する

```sh
x eget asset BurntSushi/ripgrep --json | x eget parse --tsv
```

curl で生のリリースを取得し jq で名前を抽出する（途中で parse が envelope を除去）

```sh
curl -sL https://api.github.com/repos/jqlang/jq/releases/latest | x eget parse --json | jq '.assets[].name'
```

yml envelope 出力（collectedAt 付き）、stat ツールでの集約用

```sh
< release.json x eget parse --yml
```

## 使用方法

```sh
x eget parse [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | リリースオブジェクト（envelope 除去）を 1 行の JSON として出力する |
| `--tsv` | 4 列 TSV を出力：`name \t url \t size \t digest`（ヘッダー付き） |
| `--yml` | Envelope `{release-report: {collectedAt, release}}` を yml として出力する |
| `--tty` | stdout が tty の場合の既定：ヘッダー付きの 4 列テーブル |
| `--auto` | stdout に応じて tty か tsv を自動選択する |

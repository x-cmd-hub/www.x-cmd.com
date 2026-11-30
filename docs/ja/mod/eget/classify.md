---
url: /ja/mod/eget/classify.md
---
# x eget classify

stdin からリリース JSON を読み、各 asset に fit ラベルを付ける（stdin 専用のオペレーター）


::: tip `x eget parse` と同じ stdin 入力：リリース JSON を読み、asset ごとに 1 つの fit ラベルを出力する。
ラベルの形式は `x eget assetfit` に一致する：
  - `platform/<os>/<arch>` — 単一プラットフォーム
  - `platform/<os>/universal` — 本物の fat/universal バイナリ
  - `runtime/<type>` または `runtime/<type>/<arch>` — パッケージ／インタプリタ形式

`--json` / `--yml` は 2 つの任意フィールドを追加する：`sha256`（兄弟 asset `<name>.sha256` から）、`sig`（`<name>.sig` / `.asc` / `.minisig` から）。

`--tsv` は 5 列のみ（sha256/sig なし）で、`awk` / `column` へのパイプに最適。署名やハッシュの検証が必要なら `--json` / `--yml` を使う。
:::

::: tip `x eget assetfit` とまったく同じ awk 分類器（`lib/awk/share.awk` + `lib/awk/assetfit.awk`）を実行する。変わるのは入力元の GitHub API が stdin 上の生の JSON に変わる点だけ。
したがって `x eget classify --json < release.json` は `x eget assetfit --json --yml` と同じ構造（envelope 除去後）を出力する — TypeScript 版 `lib/ts/AssetReport.ts` ポートの整合目標である。
:::


## 使用例

すべての asset に fit ラベルを付ける（5 列 TSV：name / url / size / digest / fit）

```sh
< release.json x eget classify --tsv
```

連鎖：asset が JSON を供給し、classify が fit + sha256/sig を加える

```sh
x eget asset BurntSushi/ripgrep --json | x eget classify --json
```

runtime 形式の asset をすべて探す（rpm/deb/whl/wasm など）

```sh
< release.json x eget classify --yml | grep 'runtime/'
```

## 使用方法

```sh
x eget classify [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | asset ごとに 1 オブジェクト：`{name, url, size, fit, sha256?, sig?}` |
| `--tsv` | 5 列 TSV：`name \t url \t size \t digest \t fit`（ヘッダー付き） |
| `--yml` | フラットな yml 配列、--json と同じ構造 |
| `--tty` | stdout が tty の場合の既定：5 列テーブル |
| `--auto` | stdout に応じて tty か tsv を自動選択する |

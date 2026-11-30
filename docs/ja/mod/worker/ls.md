---
url: /ja/mod/worker/ls.md
---
# x worker ls

すべてのワーカーを一覧表示する


::: tip デフォルトは TSV です。列は次のとおりです: name（ワーカー名）、pid（プロセス ID）、fingerprint（プロセスフィンガープリント）、stime（起動エポック秒）、state（ongoing / done）。
構造化された出力には --json または --yml を使用してください。
:::


## 使用方法

```sh
x worker ls [OPTIONS] [FLAGS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--ns` |  | 名前空間を指定する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--tsv` | TSV 形式で出力する |
| `--json` | JSON 形式で出力する |
| `--yml` | YAML 形式で出力する |

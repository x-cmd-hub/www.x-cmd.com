---
url: /ja/mod/skill/ls.md
---
# x skill ls

現在のプロジェクトで有効な skill を一覧表示


::: tip プロジェクトディレクトリとグローバルディレクトリを検索します。範囲を絞るには --agent を使用します。
--skill-dir を指定しない場合、すべてのエージェント（claude、codex、gemini および汎用）の
:::


## 使用方法

```sh
x skill ls [OPTIONS] [FLAGS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--agent` |  | AI エージェントの種類を指定 |
| `--skill-dir` |  | skill のディレクトリを指定 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--id` | skill ID のみを出力 |
| `--fzapp` | FZF で対話的に閲覧・管理 |
| `--preview` | 読みやすい形式で表示 |
| `--tsv` | TSV 形式で出力 |
| `--csv` | CSV 形式で出力 |

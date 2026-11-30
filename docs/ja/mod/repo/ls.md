---
url: /ja/mod/repo/ls.md
---
# x repo ls

クローン済みのコードリポジトリをすべて一覧表示する

## 使用方法

```sh
x repo ls [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--raw` | 生のパスを出力（provider/org/repo） |
| `--tsv` | TSV テーブル形式で出力（provider, owner, name, filepath） |
| `--csv` | CSV テーブル形式で出力 |
| `--app` | 対話型の csv アプリブラウザ |
| `--auto` | 自動モード（TTY→app、パイプ→tsv） |

---
url: /ja/mod/install/--env.md
---
# x install --env

現在のシステム環境情報を表示する

## 使用例

現在のシステム環境（プラットフォーム、アーキテクチャ、ディストリビューションなど）を表示する

```sh
x install --env
```

システム環境情報を JSON 形式で出力する

```sh
x install --env --json
```

## 使用方法

```sh
x install --env [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | JSON 形式で出力する（AI エージェント向け） |
| `--tsv` | TSV 形式で出力する |
| `--csv` | CSV 形式で出力する |

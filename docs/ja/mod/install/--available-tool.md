---
url: /ja/mod/install/--available-tool.md
---
# x install --available-tool

現在の環境で利用できるパッケージマネージャーを問い合わせる

## 使用例

対応するすべてのパッケージマネージャーを一覧表示する（未インストールも含む）

```sh
x install --available-tool
```

インストール済みのパッケージマネージャーのみ一覧表示する

```sh
x install --available-tool --installed
```

## 使用方法

```sh
x install --available-tool [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--installed` | インストール済みのパッケージマネージャーのみ表示する |
| `--printname` | ツール名のみを出力する |
| `--tsv` | TSV 形式で出力する |
| `--csv` | CSV 形式で出力する |
| `--app` | 対話型 app モードで表示する |

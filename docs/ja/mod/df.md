---
url: /ja/mod/df.md
---
# x df

強化版 `df` コマンド。`df` と `mount` の出力を組み合わせます。

複数の出力形式に対応：TUI アプリ、CSV、TSV、および生出力。



プラットフォーム固有の列：
- Linux/Windows: ファイルシステム、タイプ、サイズ、使用済み、空き、使用率、Mounted_path、Mounted_attr
- macOS: ファイルシステム、タイプ、サイズ、使用済み、空き、容量、iused、ifree、%iused、Mounted_path、Mounted_attr


::: tip デフォルト動作（--auto）：
- TTY：対話型 TUI を起動
- パイプ：TSV 形式で出力
:::


## 使用例

対話型表示（TTY）または TSV 出力（パイプ）

```sh
x df
```

TUI アプリでディスク使用状況を表示

```sh
x df --app
```

ディスク情報を CSV 形式で出力

```sh
x df --csv
```

ディスク情報を TSV 形式で出力

```sh
x df --tsv
```

サイズを純粋な数値形式で表示（単位変換なし）

```sh
x df --numeric
```

## 使用方法

```sh
x df
```
---
url: /ja/mod/cron/ls.md
---
# x cron ls

現在の名前空間のすべてのジョブを一覧表示する（TSV: name pattern desc once last_start last_end last_status last_exit_code cmd）


::: tip
TSV 出力でパイプ 처리に便利。x cron ls &#124; grep と組み合わせてジョブを絞り込めます
:::


## 使用方法

```sh
x cron ls|list [OPTIONS] [FLAGS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--ns` |  | 名前空間を指定する（デフォルトは DEFAULT） |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--tsv` | TSV 形式で出力する |
| `--auto` | 出力形式を自動判別する |

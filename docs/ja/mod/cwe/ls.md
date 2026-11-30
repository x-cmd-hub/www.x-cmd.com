---
url: /ja/mod/cwe/ls.md
---
# x cwe ls

キャッシュ済みのすべての CWE 行をストリーミング表示します。TTY → fzf ピッカー、パイプ → TSV。キャッシュが古い（30 日超）場合は自動的に更新します。

## 使用例

自動: stdout が TTY なら fzf ピッカー、パイプなら生の TSV。キャッシュが30vz以上経過していれば自動的に更新

```sh
x cwe ls
```

生の TSV を強制出力（awk/grep/fzf --filter へのパイプに便利）

```sh
x cwe ls --tsv
```

各行を人間向けのブロックとしてストリーム出力

```sh
x cwe ls --yml
```

各行を JSON としてストリーム出力（1行1レコード）

```sh
x cwe ls --json
```

各行を CSV としてストリーム出力

```sh
x cwe ls --csv
```

美しい固定幅テーブル（ヘッダー + 列揃え）

```sh
x cwe ls --table
```

対話型 fzf ピッカーを強制（プレビューペーン = 完全なレコード）

```sh
x cwe ls fz
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cwe ls fz](#x-cwe-ls-fz) | 対話型 fzf ピッカー（プレビューペーン = 完全なレコード） |


### x cwe ls fz

対話型 fzf ピッカー（プレビューペーン = 完全なレコード）


- **使用方法**:

```sh
x cwe ls fz|--fz
```
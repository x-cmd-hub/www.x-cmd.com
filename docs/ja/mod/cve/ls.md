---
url: /ja/mod/cve/ls.md
---
# x cve ls

キャッシュされた CVE の全行をストリーム出力します。TTY なら fzf 選択、パイプなら TSV になります。今年と去年のファイルが古い場合（1時間超）は自動的に更新します。

## 使用例

自動: stdout が TTY なら fzf ピッカー、パイプなら生の TSV。元年と去年のファイルが1時間を超えていれば自動的に更新

```sh
x cve ls
```

生の TSV を強制出力（awk/grep/fzf --filter へのパイプに便利）

```sh
x cve ls --tsv
```

各行を人間向けのブロックとしてストリーム出力

```sh
x cve ls --yml
```

各行を JSON としてストリーム出力（1行1レコード）

```sh
x cve ls --json
```

各行を CSV としてストリーム出力

```sh
x cve ls --csv
```

美しい固定幅テーブル（ヘッダー + 列揃え）

```sh
x cve ls --table
```

対話型 fzf ピッカーを強制（--yml プレビューペーン付き）

```sh
x cve ls fz
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cve ls fz](#x-cve-ls-fz) | 対話型 fzf ピッカー（プレビューペーン = x cve info --yml &lt;id&gt;） |


### x cve ls fz

対話型 fzf ピッカー（プレビューペーン = x cve info --yml &lt;id&gt;）


- **使用方法**:

```sh
x cve ls fz|--fz
```
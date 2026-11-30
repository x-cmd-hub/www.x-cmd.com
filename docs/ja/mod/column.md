---
url: /ja/mod/column.md
---
# x column

GNU `column` の awk による再実装で、100% 互換です。区切り文字付きのテキストを表に整列したり、複数行を横並びに配置したりできます。TTY ではタイトル行を自動的に反転表示し、テーブルモードでは列ごとの配色と N 行ごとの下線に対応します


::: tip
`column` と同じようにそのまま使えます。`x column -t -s : file` は GNU `column -t -s : file` と等価で、オプションを先に書きます
:::

::: tip
`--tsv` は `-t -s $'\t'` の省略形です。`--csv` はまず `x tsv fromcsv` で入力に TSV 変換を掛け、その後 `-t -s $'\t'` で表にします。引用符付きのフィールドも正しく扱われます
:::

::: tip
既定の区切り文字は空白で、連続する空白は自動的にまとめられます（GNU column と同じ動作）。空のセルを残したい場合は -n を付けてください
:::

::: tip
-t を付けない場合はフィルモードになります。各行が 1 件のエントリとして `-c <width>`（既定は端末幅、なければ 80）の中に横並びに配置されるので、`ls | x column` に最適です
:::

::: tip
着色は tty を認識します。stdout が端末ならタイトル行（1 行目）を `\033[7m...\033[0m` の反転表示にし、それ以外はそのままです。パイプ時は素のバイト列になるので `... | grep` が汚れません
:::

::: tip
NO_COLOR=1 で無効化、--color で強制的に有効化、--no-color で強制的に無効化
:::

::: tip
内部は純 shell + awk です。解析は lib/main で行い、整列と配色は lib/awk/table.awk と lib/awk/fill.awk で処理します
:::

::: tip
`column` がない環境（busybox コンテナ、Alpine イメージ、最小構成の rootfs）へのそのままの代替です。dash + awk があれば動作し、追加の依存関係はありません
:::


## 使用例

例: /etc/passwd の TSV 出力を表にする

```sh
x passwd --tsv | x column --tsv
```

例: epoch river の出力を表にする（パイプ時は自動で TSV）

```sh
x epoch river | x column --tsv
```

例: CSV 出力を表にする（--csv は引用符付きのフィールドを内部で処理する）

```sh
x csv file.csv | x column --csv
```

例: `ps` の出力を表にする（既定では空白区切り、連続する空白は自動的にまとめられる）

```sh
ps -eo pid,user,comm | x column -t
```

シナリオ: -t なし: `ls` の出力を横並びに配置（端末幅に合わせて調整）

```sh
ls | x column
```

シナリオ: 色を強制的に無効化（NO_COLOR 規約に従う）

```sh
NO_COLOR=1 x column -t -s : file
```

シナリオ: 色を強制的に有効化し、ページング用に `less -R` へパイプ

```sh
x column -t -s : --color file | less -R
```

## 使用方法

```sh
x column
```
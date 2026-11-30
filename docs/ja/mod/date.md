---
url: /ja/mod/date.md
---
# x date

現在時刻の取得、時刻形式の変換、時刻差の計算


::: tip デフォルトでは現在時刻を ISO 形式で出力します（x date dump と同じ）
--&lt;fmt&gt; を省略した場合は ISO 形式、&lt;timestamp&gt; を省略した場合は現在時刻を使用します

秒・ミリ秒・小数のタイムスタンプに対応しています (1743038674 / 1743038674123 / 1743038674.123)
:::

::: tip
開発者は効率のために timestamp_ を利用できます
:::


## 使用例

例: 現在時刻を ISO 形式で出力する (dump のデフォルト動作)

```sh
x date dump
```

例: ファイル名に適した文字列形式で出力する

```sh
x date dump --str
```

例: UTC 短縮 ID

```sh
x date dump --vlid
```

例: タイムスタンプを ISO 形式に変換する (秒/ミリ秒/小数に対応)

```sh
x date dump --iso 1743038674
```

例: strftime 形式のカスタム書式で出力する

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

例: 現在のタイムスタンプ (秒) を取得する

```sh
x date timestamp
```

例: ISO 日時文字列をタイムスタンプに変換する

```sh
x date timestamp '2026-03-27 12:00:00'
```

例: 日付文字列をタイムスタンプに変換する

```sh
x date iso2ts '2026-03-27'
```

例: vlid 短縮 ID をタイムスタンプに変換する

```sh
x date vlid2ts '260327_092434'
```

例: 2 つの日付間の日数を計算する

```sh
x date diff '2026-01-01' '2026-03-27'
```

例: 指定した日付から今日までの差を計算する

```sh
x date diff '2026-03-27'
```

例: 2 つのエポックの差 (秒) を計算する

```sh
x date minus 1743038674 1743000000
```

例: 時間差を読みやすい形式で表示する

```sh
x date minus --human 1743038674 1743000000
```

例: 日数としての差を計算する

```sh
x date minus --day 1743038674 1743000000
```

例: 2 つの日付文字列の差を求める

```sh
x date minus --human '2025-03-27' '2025-03-26'
```

例: ISO 日時文字列をタイムスタンプに解析する

```sh
x date parse '2026-03-27T09:24:34+0800'
```

例: カスタム fmt で日時文字列を解析する

```sh
x date parse --fmt '%Y/%m/%d' '2026/03/27'
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x date dump](/ja/mod/date/dump.md) | 現在時刻またはタイムスタンプを指定形式で出力します (--&lt;fmt&gt; を省略した場合は ISO 形式) |
| [x date timestamp](/ja/mod/date/timestamp.md) | 現在のタイムスタンプ (秒) を取得する、または日時文字列をタイムスタンプに変換する (さまざまな ISO 形式に対応) |
| [x date timestamp_](/ja/mod/date/timestamp_.md) | 現在のタイムスタンプを変数 x_ に保存する、または日時文字列をタイムスタンプに変換する (出力しない形式) |
| [x date iso2ts](/ja/mod/date/iso2ts.md) | ISO 形式の日時文字列をタイムスタンプ (秒) に変換する |
| [x date vlid2ts](/ja/mod/date/vlid2ts.md) | vlid 形式 (YYMMDD_hhmmss) の文字列をタイムスタンプ (秒) に変換する |
| [x date parse](/ja/mod/date/parse.md) | 書式化された日時文字列を epoch タイムスタンプに解析します (既定の fmt='%Y-%m-%dT%H:%M:%S%z'。オフセット未指定時はシステムタイムゾーンを使用します) |
| [x date diff](/ja/mod/date/diff.md) | 2 つの日付間の日数を計算します (引数が 1 つの場合は今日までの差を計算します) |
| [x date minus](/ja/mod/date/minus.md) | 2 つの時刻の差を計算します (秒・読みやすい時間・日数で出力)。epoch 秒または日付文字列を受け付けます。引数が 1 つの場合は現在時刻との差を計算します |

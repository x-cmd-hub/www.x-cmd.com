---
url: /ja/mod/date/dump.md
---
# x date dump

現在時刻またはタイムスタンプを指定形式で出力します (--&lt;fmt&gt; を省略した場合は ISO 形式)

## 使用例

例: 現在時刻を ISO 形式で出力する (dump の既定動作)

```sh
x date dump
```

例: 現在時刻を ISO 形式で明示的に指定して出力する

```sh
x date dump --iso
```

例: UTC ゼロタイムゾーンの ISO 形式

```sh
x date dump --iso0
```

例: ファイル名に適した文字列形式で出力する

```sh
x date dump --str
```

例: 変数名形式で出力する

```sh
x date dump --varname
```

例: UTC 変数名形式 (タイムゾーンオフセットなし)

```sh
x date dump --varname0
```

例: UTC 短縮 ID

```sh
x date dump --vlid
```

例: RFC 3339 形式で出力する

```sh
x date dump --rfc
```

例: Email ヘッダー形式 (RFC 2822 / RFC 5322)

```sh
x date dump --email
```

例: strftime 形式のカスタム書式で出力する

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

例: Go 风格的時刻形式で出力する

```sh
x date dump --go '2006-01-02 15:04:05 Z07:00'
```

例: タイムスタンプを ISO 形式に変換する (秒/ミリ秒/小数に対応)

```sh
x date dump --iso 1743038674
```

例: タイムスタンプを文字列形式に変換する

```sh
x date dump --str 1743038674
```

例: タイムスタンプを変数名形式に変換する

```sh
x date dump --varname 1743038674
```

例: タイムスタンプを UTC 短縮 ID に変換する

```sh
x date dump --vlid 1743038674
```

例: 出力時のタイムゾーンオフセットを指定する

```sh
x date dump --offset '+0000' --iso
```

例: 現在時刻に 1 日を加えてから書式で出力する

```sh
x date dump -v 1d --iso
```

例: 逆に生の epoch 秒を出力する

```sh
x date dump --second 1743038674
```

## 使用方法

```sh
x date dump [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 任意のタイムスタンプ (秒/ミリ秒/小数)。省略した場合は現在時刻を使用します |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--iso` | ISO 形式 YYYY-MM-DDThh:mm:ss+tz |
| `--str` | 文字列形式 YYYY-MM-DD_hh:mm:ss+tz (ファイル名に適しています) |
| `--varname` | 変数名形式 YYYY_MM_DD_hh_mm_ss_tz |
| `--vlid` | UTC 短縮 ID YYMMDD_hhmmss (可変長 ID) |
| `--rfc` | RFC 3339 形式 YYYY-MM-DD hh:mm:ss+tz (ISO 8601 互換、スペース区切り) |
| `--email` | Email ヘッダー形式 (RFC 2822 / RFC 5322): 'Fri, 27 Mar 2026 09:24:34 +0800' |
| `--fmt` | カスタム strftime 書式文字列。%Y %y %m %d %H %M %S %z %:z %_z %a %A %b %B %N %[1-9]N %% に対応 |
| `--go` | Go スタイル時刻形式 (参照 2006-01-02 15:04:05 MST)。自動的に --fmt に変換されます |
| `--offset` | タイムゾーンオフセットを明示的に指定 (例: +0800 / -0500 / +0000)。省略時はシステムのタイムゾーンを使用します |
| `--second` | 逆に生の epoch 秒を出力します (他の --&lt;fmt&gt; フラグは日付文字列を生成します) |
| `-v` | 時間差を適用します (humantime 単位: 1d/2h/30m/1y1mo または素の秒数)。その後指定形式で出力します |

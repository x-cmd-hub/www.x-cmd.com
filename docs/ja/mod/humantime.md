---
url: /ja/mod/humantime.md
---
# x humantime

秒数と人間可読な時間形式の相互変換。

入力タイプを自動判別します（整数は可読形式へ、文字列は秒数へ）。

キャッシュの有効期限の計算、所要時間の表示などに使われます。



時間単位: d(日), h(時), m(分), s(秒)


::: tip **自動モード**: 時間を直接入力すると、種類が自動判別される
- 整数（例: 3600）→ 可読形式（1h）
- 文字列（例: 2h30m）→ 秒数（9000）



**明示的なサブコマンド**: fromsec, tosec, toms, in, auto

**内部関数**: fromsec_, tosec_（x_ 変数を返し、出力はしない）



**単位の規約**:
- d(日) h(時) m(分) s(秒) — すべて小文字。`m` は *常に* 分（`x sleep 1m` が規定）
- 月は `tosec_` でサポートされていない — 月は暦の意味であり（28/29/30/31 日 + 閏年の 2 月 29 日）、固定秒数に換算することは嘘になる
- 年 (`y`) も同様に `tosec_` ではサポートされていない
- 暦による分解には内部関数 `tovar__` を使うこと。月は 2 文字の `mo` とし、strftime の `m`/`M` を **借りない** — strftime は *書式* 仕様（`%m` =「その時刻の月の番号」）であって *単位* 仕様（`1m` =「1 か月の期間」）ではない。文字を借りるのは範疇錯誤
:::


## 使用例

例: 3600秒を可読形式に変換（自動判別）

```sh
x humantime 3600
```

例: 2h30m を秒数に変換（自動判別）

```sh
x humantime 2h30m
```

例: fromsec サブコマンドを明示的に使って変換する

```sh
x humantime fromsec 86400
```

例: 1日12時間を秒数に変換

```sh
x humantime tosec 1d12h
```

例: 240秒が5分以内か判定（0 が返れば範囲内）

```sh
x humantime in 5m 240
```

例: 引数なしの場合は現在のタイムスタンプ（EPOCHSECONDS）を使用

```sh
x humantime
```

例: 小数点の秒数に対応（3661.5秒 = 1h1m1.5s）

```sh
x humantime 3661.5
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x humantime fromsec](/ja/mod/humantime/fromsec.md) | 秒数を可読形式に変換（例: 3600 → 1h） |
| [x humantime tosec](/ja/mod/humantime/tosec.md) | 可読形式を秒数に変換（既定では整数、--decimal で小数点付き） |
| [x humantime toms](/ja/mod/humantime/toms.md) | 可読形式をミリ秒に変換（例: 2h30m → 9000000） |
| [x humantime in](/ja/mod/humantime/in.md) | 指定した秒数が指定した時間範囲内か判定する |
| [x humantime auto](/ja/mod/humantime/auto.md) | 入力タイプを自動判別して変換する（デフォルトのサブコマンド） |

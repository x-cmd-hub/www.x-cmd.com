---
url: /ja/mod/uptime.md
---
# x uptime

構造化された YAML 出力に対応した強化版 `uptime` コマンド。

システムの稼働時間、ログイン中のユーザー数、ロード平均（1/5/15 分）を表示します。

ネイティブの uptime、busybox、Windows 向けの cosmo バックエンドに対応。



ロード平均はシステムがどれだけ忙しいか、つまり CPU や I/O を待っている

プロセス数を示します。3 つの値は短期（1 分）、中期（5 分）、

長期（15 分）の傾向を示します。


::: tip Windows にはネイティブの uptime がありません。x uptime は自動的に cosmo バイナリを使います。
cosmo の詳細は `x cosmo -h` を参照してください。
:::


## 使用例

稼働時間とロードを YAML 形式で表示する（デフォルト）

```sh
x uptime
```

uptime コマンドの生の出力を表示する

```sh
x uptime --raw
```

稼働時間を秒単位で表示する

```sh
x uptime get
```

起動からの累積アイドル秒数を表示する（全コアの合計）

```sh
x uptime idle
```

稼働時間、コア数、アイドル率を表示する

```sh
x uptime summary
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x uptime get](/ja/mod/uptime/get.md) | システムの稼働時間を秒単位で表示する |
| [x uptime get_](/ja/mod/uptime/get_.md) | 内部インターフェース。変数 x_ で稼働秒数を返す |
| [x uptime idle](/ja/mod/uptime/idle.md) | 起動からの累積アイドル秒数を表示する（全コアの合計） |
| [x uptime idle_](/ja/mod/uptime/idle_.md) | 内部インターフェース。変数 x_ でアイドル秒数を返す |
| [x uptime summary](/ja/mod/uptime/summary.md) | システムの稼働時間、CPU コア数、アイドル率を表示する |

---
url: /ja/mod/epoch.md
---
# x epoch

Unix エポック時刻の取得・計算・検証。秒／ミリ秒／差分／範囲／ファイルストアに対応


::: tip
スクリプトの所要時間: 冒頭で `start=$(x epoch ms)`、末尾で `x epoch minus "$start"`。-H を付けると 1h30m 形式になります
:::

::: tip
トークンやキャッシュがまもなく期限切れ？ 通常のタイムスタンプには `x epoch now --le 5m <ts>`、ストアファイルには `x epoch store is --le 5m <key>`
:::

::: tip
複数のスクリプトでキャッシュ/ロックファイルを共有するなら？ ストアを使いましょう。既定は $___X_CMD_ROOT_DATA/epoch/store/&lt;key&gt;、ディレクトリ変更は --store
:::

::: tip
接尾辞 `_` のサブコマンド（get_/ms_/real_/real3_/now_/minus_/read_）はサイレント版です。表示する代わりに x_ を設定するので、スクリプト内で後続処理できます
:::


## 使用例

例: 現在の秒単位のタイムスタンプ

```sh
x epoch get
```

例: ミリ秒の小数点付き現在時刻

```sh
x epoch real
```

例: そのタイムスタンプから現在までの秒数

```sh
x epoch minus 1710000000
```

例: ビルド成果物に現在の epoch を記録する

```sh
x epoch store write build-artifacts
```

シナリオ: トークンの経過時間が 10 分〜1 時間か検証（まもなく期限切れになるかの確認）

```sh
x epoch now --le 1h --ge 10m 1710000000
```

シナリオ: ユーザーキャッシュディレクトリのタイムスタンプが 5 分以内か確認

```sh
x epoch now --le 5m -f "$HOME/.local/cache/myapp.start.epoch"
```

シナリオ: パッケージメタデータに記録 + 7 日 TTL チェック（完全な流れ）

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

シナリオ: ユーザーキャッシュディレクトリのタイムスタンプ + 1 日 TTL チェック

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x epoch get](/ja/mod/epoch/get.md) | 現在の Unix タイムスタンプを取得（整数秒） |
| [x epoch ms](/ja/mod/epoch/ms.md) | 現在の Unix タイムスタンプを取得（整数ミリ秒、例: 1710000000123） |
| [x epoch real](/ja/mod/epoch/real.md) | 現在の Unix タイムスタンプを取得（ミリ秒の小数点付き秒数、例: 1710000000.123） |
| [x epoch day](/ja/mod/epoch/day.md) | 現在の整数日番号（epoch/86400、同一日内は一定） |
| [x epoch river](/ja/mod/epoch/river.md) | 時の流れの中のいくつかの座標 |
| [x epoch minus](/ja/mod/epoch/minus.md) | タイムスタンプの差分を計算。人間向けの出力は任意 |
| [x epoch now](/ja/mod/epoch/now.md) | タイムスタンプが現在から一定期間内か確認する（--le と/または --ge の指定が必須） |
| [x epoch store](/ja/mod/epoch/store.md) | ストアを基盤とする epoch ファイル操作（write / read / is / rm）。--store/--fp でパスを上書きできます |

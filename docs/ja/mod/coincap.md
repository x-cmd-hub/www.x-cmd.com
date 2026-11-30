---
url: /ja/mod/coincap.md
---
# x coincap

CoinCap は、1,000 以上の暗号資産のリアルタイム価格を提供するプラットフォームです。

CoinCap API を活用し、このモジュールは CoinCap の豊富なデータソースを直接ターミナルにもたらします。

没入感のある対話型体験 (TUI) と柔軟なデータ照会機能を提供し、JSON/CSV 出力にも対応しているため、スクリプト開発や自動解析が容易です。


::: tip
CoinCap の apikey を取得: https://pro.coincap.io/dashboard
:::


## 使用例

例: CoinCap から暗号資産のリアルタイム市場データを取得

```sh
x coincap
```

例: 対話型 app でリアルタイムデータを表示

```sh
x coincap --app
```

例: 市場データを JSON 形式で出力

```sh
x coincap --json
```

例: 市場データを CSV 形式で出力

```sh
x coincap --csv
```

例: API 設定を対話的に初期化

```sh
x coincap init
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x coincap init](/ja/mod/coincap/init.md) | 対話モードで設定を初期化する |
| [x coincap --cfg](/ja/mod/coincap/--cfg.md) | apikey などの設定項目を管理する |
| [x coincap --cur](/ja/mod/coincap/--cur.md) | 現在のセッションのデフォルト値の管理 |

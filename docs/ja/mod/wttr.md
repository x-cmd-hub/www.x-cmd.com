---
url: /ja/mod/wttr.md
---
# x wttr

wttr は天気予報モジュールで、wttr.in を通じて任意の場所のリアルタイム天気情報と 3 日間の予報を取得します。都市、空港（IATA コード）、GPS 座標、エリアコードに対応しています。月相の表示や、温度・風速の単位カスタマイズも可能です。

## 使用例

例: 現在の場所の天気を表示する

```sh
x wttr
```

例: 中華市の天気を表示する

```sh
x wttr zhongshan
```

例: 北京の天気を表示する

```sh
x wttr Beijing
```

例: 現在の月相を表示する

```sh
x wttr moon
```

例: 指定した日付の月相を表示する

```sh
x wttr moon@2024-01-01
```

例: 対話型 app で天気を表示する

```sh
x wttr --app
```

例: 今日の天気を表示する (簡潔な形式)

```sh
x wttr --api "?1n"
```

例: メートル単位で天気を表示する

```sh
x wttr --unit m
```

例: 米国単位で天気を表示する

```sh
x wttr --unit u
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x wttr :help](/ja/mod/wttr/:help.md) | wttr.in 公式ヘルプドキュメントを参照する |
| [x wttr --app](/ja/mod/wttr/--app.md) | 現在の場所の天気予報を表示する |
| [x wttr --api](/ja/mod/wttr/--api.md) | 指定したパラメータを提供する |
| [x wttr --unit](/ja/mod/wttr/--unit.md) | 温度と風速の単位を全体設定する。既定では adapt（自動判別） パラメータを使用する |

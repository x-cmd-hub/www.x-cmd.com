---
url: /ja/mod/gcal.md
---
# x gcal

この拡張モジュールは GNU gcal をラップし、設定と動作のカスタマイズを簡単にして、機能をさらに拡張します。

## 使用例

対話モードの 설정を開始し、国コードとカレンダー形式を設定する

```sh
x gcal --init
```

今月のカレンダーを表示する。

```sh
x gcal
```

2025 年のカレンダーを表示する。

```sh
x gcal 2025
```

祝日用的にサポートされるすべての国コードを一覧表示する

```sh
x gcal cc
```

中国の法定祝日を使用するようカレンダーを設定する

```sh
x gcal --cfg cc=CN
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gcal -hh](/ja/mod/gcal/-hh.md) | 拡張ヘルプを表示してプログラムを終了する |
| [x gcal -L](/ja/mod/gcal/-L.md) | ソフトウェアライセンスを表示してプログラムを終了する |
| [x gcal -V](/ja/mod/gcal/-V.md) | バージョン情報を表示してプログラムを終了する |
| [x gcal -p](/ja/mod/gcal/-p.md) | 外部のページャー `less` を通して出力する |
| [x gcal init](/ja/mod/gcal/init.md) | 対話モードで設定を初期化する |
| [x gcal cfg](/ja/mod/gcal/cfg.md) | 設定ファイルと環境設定（国コードやカレンダー形式など）を管理する |
| [x gcal cur](/ja/mod/gcal/cur.md) | 現在のセッションの既定値の管理 |
| [x gcal cc](/ja/mod/gcal/cc.md) | 祝日設定で使える国コードを表示する |
| [x gcal --runmain](/ja/mod/gcal/--runmain.md) | gcal コマンドを直接実行する（システムにインストールされた gcal を優先し、なければ pixi exec が提供する gcal を使用します）。 |

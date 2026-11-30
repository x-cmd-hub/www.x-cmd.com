---
url: /ja/mod/smart.md
---
# x smart

smartctl はディスクの制御と監視を行うツールで、SMART（セルフモニタリング・アナリシス・アンド・レポーティング・テクノロジー）データを含めたディスクの健全性を確認するために使用されます。

このモジュールは、smartctl ツールをインストールせずにすぐに使えるようにし、ローカルのディスクデバイスを対話的に一覧表示して、検査したいディスクをユーザーが簡単に選べるようにすることを目的としています。


::: tip smartctl コマンドはディスクの SMART データにアクセスするために root 権限で実行する必要があります。
Linux ユーザーの場合は sudo モジュールが自動的に呼び出され、sudo プレフィックスを追加せずにコマンドを実行します
:::


## 使用例

利用可能なすべてのディスクパスを一覧表示する

```sh
x smart --ls
```

対話型 UI を開いてディスクを選択し、すべての SMART 情報を表示する

```sh
x smart
```

macOS でディスク /dev/disk0 のすべての SMART 情報を表示する

```sh
x smart -a /dev/disk0
```

ディスクの SMART 情報を基に Gemini でレポートを生成する

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

対話型 Gemini セッションを開いてディスクの SMART 情報について議論する

```sh
x smart -a /dev/disk0 | @gemini
```

smartmontools.com のウェブサイトで "disk health" に関連するコンテンツを検索し、結果を対話型のテーブル形式で表示する

```sh
x smart : disk health
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x smart --app](/ja/mod/smart/--app.md) | ディスクのすべての SMART 情報を対話的に表示する |
| [x smart --ls](/ja/mod/smart/--ls.md) | 利用可能なディスクパスを一覧表示する |
| [x smart ddgo](/ja/mod/smart/ddgo.md) | DuckDuckGo を使用して smartmontools.com のウェブサイトで関連情報を検索する |

---
url: /ja/mod/scorecard.md
---
# x scorecard

OpenSSF Scorecard は、オープンソースプロジェクトのセキュリティとベストプラクティスの準拠状況を自動評価する、Open Source Security Foundation (OpenSSF) が開発したプロジェクトです。

`x scorecard` モジュールは scorecard.dev の API サービスをよりシンプルなコマンドにまとめ、開発者や利用者が Scorecard を更好地活用して潜在的なセキュリティリスクを特定できるようにしています。


::: tip
`x scorecard help` を実行すると scorecard コマンドのヘルプが表示されます
:::


## 使用例

github.com/ossf/scorecard プロジェクトの OpenSSF Scorecard を表示する

```sh
x scorecard info github.com/ossf/scorecard
```

OpenSSF Scorecard がサポートしているオープンソースプロジェクトを検索する

```sh
x scorecard search
```

github.com/ossf/scorecard プロジェクトの OpenSSF Scorecard レポートを開く

```sh
x scorecard open github.com/ossf/scorecard
```

## 使用方法

```sh
x scorecard [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `scorecard` のサブコマンドまたはオプションを拡張する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x scorecard info](/ja/mod/scorecard/info.md) | オープンソースソフトウェアの OpenSSF Scorecard を表示する |
| [x scorecard search](/ja/mod/scorecard/search.md) | OpenSSF Scorecard がサポートしているオープンソースプロジェクトを検索する |
| [x scorecard open](/ja/mod/scorecard/open.md) | 指定したプロジェクトの OpenSSF Scorecard レポートを開く |
| [x scorecard update](/ja/mod/scorecard/update.md) | ローカルの scorecard インデックスデータを更新する |

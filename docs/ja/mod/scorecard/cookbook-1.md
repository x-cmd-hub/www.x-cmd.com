---
url: /ja/mod/scorecard/cookbook-1.md
---

# x scorecard - OpenSSF Scorecard によるセキュリティ評価

OpenSSF Scorecard は、オープンソースセキュリティ財団 (OpenSSF) が開発しているプロジェクトで、オープンソースプロジェクトのセキュリティとベストプラクティスの遵守状況を自動的に評価します。`x scorecard` モジュールは scorecard.dev の API サービスをより扱いやすいコマンドにまとめ、Scorecard を使って潜在的なセキュリティリスクを見分けやすくしています。

## ヘルプを表示する

`x scorecard help` コマンドを実行すると、利用できるすべてのサブコマンドとオプションのヘルプ情報が表示されます。

## プロジェクトのセキュリティスコアを表示する (info/i)

`info` または `i` サブコマンドで、指定したオープンソースプロジェクトの OpenSSF Scorecard スコアを表示します。GitHub リポジトリのアドレスなど、プロジェクトのアドレスを指定できます。

```bash
x scorecard info github.com/ossf/scorecard
```

このコマンドはプロジェクトのスコア結果を表示します。`--json`、`--yaml`、`--csv` パラメータで出力形式も指定できます:

```bash
x scorecard info --json github.com/ossf/scorecard  # JSON 形式での出力
x scorecard info --yaml github.com/ossf/scorecard  # YAML 形式での出力
x scorecard info --csv github.com/ossf/scorecard   # CSV 形式での出力
```

## 対応しているプロジェクトを検索する (search/s)

`search` または `s` サブコマンドで、OpenSSF Scorecard が対応しているオープンソースプロジェクトを検索します。検索キーワードを指定できます:

```bash
x scorecard search kubernetes
```

## プロジェクトのレポートを開く (open)

`open` サブコマンドで、指定したプロジェクトの OpenSSF Scorecard レポートを開きます:

```bash
x scorecard open github.com/ossf/scorecard
```

プロジェクトの Scorecard レポートページが開きます (システムにデフォルトのブラウザが設定されている場合)。

## ローカルインデックスを更新する (update)

`update` サブコマンドはローカルの Scorecard インデックスデータを更新し、最新のプロジェクト情報を得られるようにします:

```bash
x scorecard update
```

## 使用例

::::ul
:::li プロジェクトの OpenSSF Scorecard を表示
`x scorecard info github.com/ossf/scorecard`
:::

:::li "kubernetes" を含むプロジェクトを検索
`x scorecard search kubernetes`
:::

:::li プロジェクトの OpenSSF Scorecard レポートを開く
`x scorecard open github.com/ossf/scorecard`
:::
::::

::: tip
OpenSSF Scorecard はオープンソースプロジェクトの安全性を評価する手助けになります
:::

## 詳細情報

詳しい情報は [https://x-cmd.com](https://x-cmd.com) をご覧ください。

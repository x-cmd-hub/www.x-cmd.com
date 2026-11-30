---
url: /ja/mod/install/--report.md
---
# x install --report

ソフトウェアの最新のプロジェクトカード（人気度、最近の活動、scorecard）を描画する


::: tip x-cmd-install-stat から latest.card.yml を取得し、1 日間キャッシュするため、fzf のプレビューが何度もネットワークにアクセスしません。
同時に、fzf の選択ペイン右側に表示される内容でもあります。
:::


## 使用例

jq の最新のプロジェクトカードを描画する

```sh
x install --report jq
```

jq の生のカード YAML を出力する

```sh
x install --report --yml jq
```

## 使用方法

```sh
x install --report [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 問い合わせるソフトウェア名 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yml` | 描画されたカードではなく、生のカード YAML を出力する |

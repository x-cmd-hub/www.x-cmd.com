---
url: /ja/mod/skill0.md
---
# <span class="flex items-center justify-between gap-1"><span>x skill0</span> <span class="text-x-brand">🔥</span></span>

Skill0 は、ゼロのスキルとして設計された特殊な種類のスキルです。

それは、ベストプラクティスやデータ/行動の規約（rule、score など）を含む、分野を横断するメタナレッジを集約します。

情報密度を下げ、LLM がツールを使って、現在の環境に応じて、第一公式ドキュメント、ネットワーク、スキルコミュニティからリアルタイムに情報（x rfc、x cve、x wkp、agent-browser など）を取得し、理解に基づいて実行し、最適なパーソナライズドなスキル集合と記憶を形成するよう促します。


::: tip 汎用 skill は最新の運用ガイド・データ・知識・手法を提供します（内容は豊かですが、常に更新されているとは限りません）。
Skill0 は分野を横断するメタナレッジ（ベストプラクティス + データ/行動の規約、rule、score など）を集約し、意図的に少なく保ち、LLM に適切なツール（x wkp / x rfc / x cve、ブラウザー、検索エンジンなど）を使って最新の知識と現在の環境に最も適した実践を取得するよう促します。
:::

::: tip LLM は訓練データ・手法・思考の連鎖を常に更新しますが、データハルシネーションに解はありません — 無損失圧縮を期待することはできません。コミュニティや個人の skill は、更新されていない場合やセキュリティ上の問題がある場合があります。
考え方：LLM の常に更新される能力を活用して、外部の skill を読み取る。理解したうえで、現在の環境に応じて第一公式データと形式論理で検証し、自分に合った skill 集合と記憶を形成する。
:::


## 使用例

すべての sub-skill を一覧する。

```sh
x skill0 ls
```

後続処理に適した TSV 出力。

```sh
x skill0 ls --tsv
```

ccal を SKILL.md パスに解決する。

```sh
x skill0 which ccal
```

bucket/slug 形式で。

```sh
x skill0 which data/ccal
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x skill0 ls](/ja/mod/skill0/ls.md) | skill0 カタログを一覧する。TTY では表、パイプでは TSV。 |
| [x skill0 which](/ja/mod/skill0/which.md) | sub-skill 名を絶対パスに解決する。 |

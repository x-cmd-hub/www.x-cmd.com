---
url: /ja/mod/ddgo.md
---
# x ddgo

インターネット検索エンジン DuckDuckGo の CLI

## 使用例

例: bash に関する情報を検索する

```sh
x ddgo bash
```

例: bash の検索結果トップ 10 件を取得

```sh
x ddgo --top 10 bash
```

例: AI で要約した bash の検索結果

```sh
x ddgo --ai bash
```

例: x-cmd.com 上で jq を検索し JSON で出力

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

例: python tutorial の結果を 5 件取得

```sh
x ddgo dump --top 5 python tutorial
```

例: 対話型 UI で検索結果を表示する

```sh
x ddgo dump --app linux commands
```
## はじめに



ddgo モジュールはインターネット検索エンジン DuckDuckGo の CLI ツールです

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ddgo dump](/ja/mod/ddgo/dump.md) | 検索して結果を表示 |
| [x ddgo --ai](/ja/mod/ddgo/--ai.md) | AI を使用して最も関連性の高い回答を選び、内容を要約する |
| [x ddgo init](/ja/mod/ddgo/init.md) | 対話モードでプロキシ設定を初期化する |
| [x ddgo --cfg](/ja/mod/ddgo/--cfg.md) | プロキシを管理 |

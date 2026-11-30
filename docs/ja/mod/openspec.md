---
url: /ja/mod/openspec.md
---
# x openspec

これは OpenSpec 用の拡張モジュールで、ユーザーが迅速にインストールして利用できるように設計されています。

OpenSpec は、軽量な仕様駆動フレームワークであり、標準化された開発プロセスを通じて人間の開発者と AI コーディングアシスタントの協働を効率化することを目的としています。

Claude Code、Codex、Cursor など、10 種類を超える主要な AI ツールに対応しています。API キーは不要で、MCP への依存もありません。

## 使用例

プロジェクトを初期化する

```sh
x openspec init
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x openspec init](/ja/mod/openspec/init.md) | プロジェクトを初期化する |
| [x openspec update](/ja/mod/openspec/update.md) | OpenSpec の指示ファイルを更新する |
| [x openspec list](/ja/mod/openspec/list.md) | 項目を一覧表示する（デフォルトは変更）。仕様を一覧表示するには --specs を使う。 |
| [x openspec view](/ja/mod/openspec/view.md) | 仕様と変更の対話型ダッシュボードを表示する |
| [x openspec change](/ja/mod/openspec/change.md) | OpenSpec の変更提案を管理する |
| [x openspec archive](/ja/mod/openspec/archive.md) | 完了した変更をアーカイブし、メインの仕様を更新する |
| [x openspec spec](/ja/mod/openspec/spec.md) | OpenSpec の仕様を管理・表示する |
| [x openspec validate](/ja/mod/openspec/validate.md) | 変更と仕様を検証する |
| [x openspec show](/ja/mod/openspec/show.md) | 変更または仕様を表示する |

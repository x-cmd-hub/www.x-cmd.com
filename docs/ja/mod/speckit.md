---
url: /ja/mod/speckit.md
---
# x speckit

Spec Kit 用の拡張モジュールで、その中核コンポーネントである Specify CLI（コマンド：specify）をすばやくインストールして使うように設計されています。

Spec Kit は仕様駆動開発のためのツールであり、開発者や AI ツールが「要件 → 計画 → タスク → 実装」のワークフローを標準化するよう導きます。

この手法は「勘によるプログラミング」による不確実性を排除し、開発プロセスの各段階を最初に定めた目標にしっかりと紐づけることで、極めて予測可能で高品質な成果物的を実現します。

## 使用例

現在のディレクトリで初期化する（AI の対話式選択）

```sh
x speckit init
```

Claude アシスタントで初期化する

```sh
x speckit init my-project --ai claude
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x speckit init](/ja/mod/speckit/init.md) | 最新のテンプレートから新しい Specify プロジェクトを初期化する（`x speckit specify init` と同等） |
| [x speckit check](/ja/mod/speckit/check.md) | 必要なツールがすべてインストールされているか確認する |
| [x speckit specify](/ja/mod/speckit/specify.md) | specify コマンドを使用する |

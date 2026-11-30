---
url: /ja/mod/gh/action.md
---
# x gh action

GitHub Action 管理

## 使用例

リポジトリのワークフローを一覧表示する

```sh
x gh action workflow ls --repo <owner/repo>
```

ワークフローの実行概要を一覧表示する

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

リポジトリのワークフロー実行を一覧表示する

```sh
x gh action run ls --repo <owner/repo>
```

&lt;owner/repo&gt; リポジトリの成果物から &lt;artifact_id&gt; 成果物をローカルのデフォルトパスにダウンロードする

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh action workflow](/ja/mod/gh/action-workflow.md) | ワークフロー管理 |
| [x gh action run](/ja/mod/gh/action-run.md) | 実行管理 |
| [x gh action artifact](/ja/mod/gh/action-artifact.md) | アーティファクト管理 |

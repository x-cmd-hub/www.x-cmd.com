---
url: /ja/mod/skill.md
---
# x skill

Agent Skill を管理して LLM のタスク実行能力を向上させる。



Skill は特定のタスクについて LLM の能力を拡張する再利用可能な機能です。

このモジュールでは、各種 AI エージェント向けの skill の一覧表示、追加、削除、管理ができます。


::: tip クイックスタート:
1. 'x skill lr' を実行して、利用可能なすべての skill を表示する
2. 'x skill ls' を実行して、現在のプロジェクトで有効な skill を表示する
3. 'x skill suggest' を実行して、プロジェクト向けの AI 推奨 skill を取得する
:::

::: tip Skill のソース接頭辞:
- clawhub/*        — Clawhub プラットフォーム
- x-mod/*          — x-cmd 内蔵モジュール
- &lt;author&gt;/&lt;name&gt;  — awesome リスト（自動キャッシュ、例: anthropics/pptx）
- GitHub URL       — リポジトリから直接インストール
:::

::: tip x-mod/* は x-cmd の内蔵モジュールを表します。
ドキュメントは 'x &lt;mod&gt; --help' で確認できます。

セッションをまたいで保持するには、AGENTS.md に記載してください。
:::

::: tip エージェントの skill ディレクトリ（--agent 指定時）:
claude → .claude/skills/    gemini → .gemini/skills/

codex  → .codex/skills/     その他  → .agents/skills/

--agent 未指定時は .agents/skills/ と .claude/skills/ の両方にインストール。

グローバルスコープ: ~/.&lt;agent&gt;/skills/

--skill-dir で上書き可能。
:::


## 使用例

例: 利用可能なすべての skill を一覧表示

```sh
x skill lr
```

例: 現在のプロジェクトで有効な skill を一覧表示

```sh
x skill ls
```

例: AI 推奨の skill を自動適用

```sh
x skill suggest --auto
```

例: pptx skill を追加

```sh
x skill add anthropics/pptx
```

例: claude-code agent のみに pptx skill を追加

```sh
x skill add anthropics/pptx --agent claude
```

例: GitHub リポジトリから複数の skill を追加

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

例: 現在のプロジェクトから skill-creator skill を削除

```sh
x skill rm --skill-dir .claude/skills anthropics/skill-creator
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x skill ls-remote](/ja/mod/skill/ls-remote.md) | リモートリポジトリから利用可能なすべての skill を一覧表示 |
| [x skill ls](/ja/mod/skill/ls.md) | 現在のプロジェクトで有効な skill を一覧表示 |
| [x skill info](/ja/mod/skill/info.md) | 指定した skill のインデックス情報を表示 |
| [x skill cat](/ja/mod/skill/cat.md) | 指定した skill の全内容を表示 |
| [x skill which](/ja/mod/skill/which.md) | 指定した skill のファイルパスを表示 |
| [x skill update](/ja/mod/skill/update.md) | skill データインデックスを更新 |
| [x skill suggest](/ja/mod/skill/suggest.md) | プロジェクトのコンテキストに基づいて適切な skill を推奨 |
| [x skill dir](/ja/mod/skill/dir.md) | 指定した skill ディレクトリを要約して一覧表示 |
| [x skill add](/ja/mod/skill/add.md) | 現在のプロジェクトに skill を追加（デフォルトで .agents/skills/ と .claude/skills/ の両方にインストール） |
| [x skill rm](/ja/mod/skill/rm.md) | 現在のプロジェクトから skill を削除 |

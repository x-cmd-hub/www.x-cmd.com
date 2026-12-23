---
url: /ja/mod/agent.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span>

x-cmd を Claude、Codex、Cursor、Kimi などの AI ツールに統合します。



2 つの動作モード:
1. request - 単発の迅速な呼び出しで、簡単な質問応答に適する
2. job - 長期タスクの反復実行で、自動的に計画・実行し完了するまで継続


::: tip
初回使用時は、まず `x agent setup` を実行して初期化し、次に `x agent --cfg zero_harness=claude` を実行してデフォルトの AI ツールを設定してください
:::

::: tip クイックスタート:
1. `x agent request "Explain this code"` —— 単発の質問応答
2. `x agent run "Add unit tests"` —— 自動的に反復してタスクを完了
3. `x agent run ./agent.md "Fix the bug"` —— 事前定義した設定で実行
:::

::: tip Harness は AI ツールの呼び出しインターフェースです。よく使う選択肢:
- claude —— Claude Code（最も機能が充実、推奨）
- codex —— OpenAI Codex
- codex-ds —— OpenAI Codex + DeepSeek モデル
- kimi-cli —— Kimi CLI
- gemini-cli —— Google Gemini
- opencode —— オープンソースのマルチモデルツール

完全な一覧は `x agent --cfg` のヒントを参照
:::

::: tip job のタスクデータはデフォルトで `~/.x-cmd/data/agent/job/` に保存され、タスクごとに 1 つのディレクトリ（タイムスタンプ名）が作られます
`--job-id` を使うと複数のコマンド間で同じタスクを参照できます。例:



`x agent run --job-id mytask ./agent.md "do it"` を実行してから `x agent job status --job-id mytask`
:::

::: tip `tdown` は `teardown` の短縮形で、設定の解体 / 撤去を意味します。
`setup` が行ったことを取り消します。つまり、`setup` がインストールした x-cmd のプロンプトと skill0 のシンボリックリンクを削除します。
:::

::: tip claude-code は 2.1.41+ でないと `claude auth` サブコマンドをサポートしません
アップグレード: `x env use claude-code` または `npm install -g @anthropic-ai/claude-code`
:::


## 使用例

例: 初期化してデフォルトの AI ツールを選択する

```sh
x agent init
```

例: AI ツールの初回セットアップ

```sh
x agent setup
```

例: Claude をデフォルトのツールに設定する

```sh
x agent --cfg zero_harness=claude
```

例: 単発の AI 質問応答

```sh
x agent request "Explain this code"
```

例: 長期タスクを作成して実行する

```sh
x agent run "Add unit tests"
```

例: 設定を使って標準化タスクを実行する

```sh
x agent run ./agent.md "Fix the bug"
```

例: workspace でインタラクティブな AI チャットを開始する

```sh
x agent chat --workspace ./myproject
```

例: タスクの状態を確認する（YAML 形式）

```sh
x agent job status --job-id mytask --yml
```

例: Claude Code のセッションログを解析し、ターンごとのコストと効率の統計を抽出する

```sh
x agent stat parse claude --session-id <uuid>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x agent init](/ja/mod/agent/init.md) | agent 設定を初期化し、インタラクティブにデフォルトの AI ツールを選択して設定する |
| [x agent setup](/ja/mod/agent/setup.md) | ワンクリックで主要な AI ツールをすべて設定し、x-cmd のプロンプトとスキルを自動インストールする |
| [x agent tdown](/ja/mod/agent/tdown.md) | setup 設定を解体 (teardown) し、x-cmd のプロンプトと skill0 のシンボリックリンクを削除する |
| [x agent unify](/ja/mod/agent/unify.md) | 分散した AI ツールの設定を統一された ~/AGENTS.md にマージする |
| [x agent request](/ja/mod/agent/request.md) | 単発の非インタラクティブ AI タスク — プロンプトを送信した後、コマンドを自動実行し、ファイルを編集して終了する |
| [x agent chat](/ja/mod/agent/chat.md) | セッション再利用と workspace バインドをサポートするインタラクティブな AI 対話を起動する |
| [x agent --cfg](/ja/mod/agent/--cfg.md) | 永続設定（ファイルに書き込まれ、shell セッション間で有効） |
| [x agent --cur](/ja/mod/agent/--cur.md) | 一時設定（現在の shell セッションのみ有効、ファイルに書き込まない） |
| [x agent run](/ja/mod/agent/run.md) | [ショートカットエイリアス] `x agent job run` と同等で、事前定義した agent 設定でタスクを実行する |
| [x agent isready](/ja/mod/agent/isready.md) | agent の初期化が完了しているか確認する |
| [x agent job](/ja/mod/agent/job.md) | 長期反復タスクを管理する（作成、実行、監視、停止） |
| [x agent stat](/ja/mod/agent/stat.md) | [実験的] AI agent のセッションログからターンごとのコストと効率の統計を抽出する |
| [x agent classify](/ja/mod/agent/classify.md) | LLM を使ってコンテンツを事前定義されたカテゴリに分類する（--category で候補を定義、位置引数の `-` は stdin を読む） |

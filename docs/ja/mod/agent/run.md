---
url: /ja/mod/agent/run.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> run

[ショートカットエイリアス] `x agent job run` と同等で、事前定義した agent 設定でタスクを実行する


::: tip
ショートカットエイリアス: `x agent run` は `x agent job run` のショートカットで、完全に同等
:::

::: tip run と exec の違い:
- run: agent.md 設定ファイルが必要。標準化・再利用可能なワークフローに適している


- exec: 直接要件を記述。一回限り・探索的なタスクに適している



run は exec のすべてのパラメータをサポート (--harness, --max-iterations など)
:::

::: tip agent.md ファイル形式の例:
```

# Role

You are a senior frontend developer.


# Rules

- Use TypeScript

- Follow React best practices

```



サポートされているファイル: GOAL.md, AGENTS.md, AGENT.md, agent.md, SKILL.md, skill.md, CLAUDE.md, CODEX.md, GEMINI.md
:::

::: tip よく使うパラメータの組み合わせ:
--yolo: 危険な操作を自動承認 (ファイル削除など)



--skill: 追加スキルを読み込み, 例: `x agent run --skill python --skill docker ./agent.md "deploy"`



--goal: 設定ファイルのタスク目標を上書き



--prompt: システムプロンプトを追加
:::


## 使用例

例: agent.md 設定で標準化タスクを実行

```sh
x agent run ./agent.md "Implement OAuth2 login"
```

例: yolo モードで自動デプロイ (危険な操作の確認をスキップ)

```sh
x agent run --yolo ./deployment-agent/ "Deploy to production"
```

例: job-id を指定 + スキルを読み込み、後で状態を追跡しやすい

```sh
x agent run --job-id auth-refactor --skill python ./backend-agent/ "Refactor auth"
```

例: 反復回数を制限 + デバッグモードで問題を素早く特定

```sh
x agent run --max-iterations 10 --debug ./test-agent/ "Fix failing tests"
```

例: 特定の harness + 連続セッションで長時間タスクに対応

```sh
x agent run --harness claude --continuous ./chat-agent/ "Implement chat feature"
```

## 使用方法

```sh
x agent run [OPTIONS] [FLAGS] <#1> <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | agent 設定ファイルまたはディレクトリのパス |
| `#n` | 追加引数/説明テキスト |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--skill` |  | 追加スキルを読み込み (複数回使用可能) |
| `--job-dir` |  | ジョブ記録ディレクトリの親パス |
| `--job-id` |  | ジョブ ID (デフォルトではタイムスタンプとして自動生成, 例: 260527_193035) |
| `--goal` |  | タスク目標の説明を上書き |
| `--prompt` |  | システムプロンプトを追加 |
| `--exp` |  | 歴史的な経験と教訓を注入 (AI の意思決定に影響) |
| `--harness` |  | AI ツールインターフェースを指定 |
| `--max-iterations` |  | 最大反復回数 (無限ループ防止, デフォルト 100) |
| `--inrow` |  | 連続して進展がない場合に停止するしきい値 (デフォルト 2) |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--continuous` | 連続セッションモード (すべての反復が同じセッションを共有し、完全なコンテキストを維持) |
| `--debug` | デバッグログを出力し、各反復の内部リクエストを確認 |

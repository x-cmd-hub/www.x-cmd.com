---
url: /ja/mod/agent/init.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> init

agent 設定を初期化し、インタラクティブにデフォルトの AI ツールを選択して設定する


::: tip `x agent init` は何をするの？
デフォルトの AI ツール（例: Claude Code、Codex、Kimi CLI）を選択して設定します。

通常は一度だけ実行します。後で `x agent --cfg` でデフォルトを表示または変更できます。

注意: init は setup ではありません。
- init: デフォルトの AI ツールを選び、ログイン / API キーを確認します。
- setup: x-cmd のプロンプトとスキルを AI ツールのディレクトリにインストールします。

推奨: まず `x agent init` を実行し、次に `x agent setup` を実行します。

デフォルトを変更せずに一時的にツールを切り替えたい場合は、`x agent --cur set zero_harness=<tool-name>` を使用します。
:::

::: tip サポートされている AI ツール:
- claude / claude-* — Claude Code と各プロバイダー向けバリアント
- codex — OpenAI Codex
- codex-ds — OpenAI Codex + DeepSeek モデル
- cursor — Cursor Agent
- gemini-cli — Google Gemini
- opencode — オープンソースのマルチモデルツール
- kimi-cli — Kimi CLI
:::


## 使用例

例: 設定を初期化し、デフォルトの AI ツールを対話的に選択（最小モード）

```sh
x agent init
```

例: フル設定モード、サポートされているすべての AI ツールを表示

```sh
x agent init --full
```

## 使用方法

```sh
x agent init
```
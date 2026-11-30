---
url: /ja/mod/claude.md
---
# x claude

claude-code は Anthropic が開発したターミナルベースの AI プログラミングエージェントです。

Claude Opus または Sonnet モデルにより、自然言語でのセマンティックなコードベース検索、パッチ生成、コマンド実行、Git 操作が可能です。

並列処理向けのサブエージェントワークフローをサポートし、コマンドラインから直接開発者の生産性を向上させます。

プロジェクト: https://github.com/anthropics/claude-code


::: tip x-cmd は claude-code をサードパーティモデルで実行する方法を複数提供しています:
- オンデマンド: `x claude mm` (MiniMax)、`x claude glm` (Zhipu)、`x claude or` (OpenRouter) などのコマンドで該当モジュールから API キーを取得し、claude-code を直接実行します
- グローバル設定: `x claude use glm` で設定を ~/.claude/settings.json に書き込むと、以後 `claude` を直接実行するとそのモデルが使われます
- プロジェクト設定: `x claude use --project glm` で設定を現在のプロジェクトの .claude/settings.local.json に書き込むと、そのプロジェクトのみに影響します
:::


## 使用例

Claude Code を使用

```sh
x claude
```

FZF アプリを起動してローカルセッションを対話的に閲覧・管理する

```sh
x claude sess
```

Claude Code の自動 Co-Author 署名をコミットから削除する

```sh
x claude attribution rm
```

el テーマで Claude Code のステータスラインを設定する (デフォルト)

```sh
x claude stl setup
```

過去 7 日間のトークン使用量とコストを表示する

```sh
x claude usage
```

claude-code を起動して DeepSeek V4 モデルに接続します。

```sh
x claude ds
```

claude-code を MiniMax Coding Plan を使用するように設定する

```sh
x claude use minimax
```

claude-code を Xiaomi Token Plan を使用するように設定する

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

## 使用方法

```sh
x claude [FLAGS] [SUB_COMMAND]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yolo` | すべての操作を自動承認する (--dangerously-skip-permissions のエイリアス) |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claude use](/ja/mod/claude/use.md) | claude-code が指定したサードパーティのモデルプロバイダーを使用するように設定する |
| [x claude unuse](/ja/mod/claude/unuse.md) | claude-code からサードパーティのモデルプロバイダー設定を削除し、Anthropic のデフォルト API に戻す |
| [x claude openrouter](/ja/mod/claude/openrouter.md) | claude-code を起動し、OpenRouter 経由で AI モデルを利用する |
| [x claude deepseek](/ja/mod/claude/deepseek.md) | claude-code を起動して DeepSeek モデルに接続する。 |
| [x claude kimi](/ja/mod/claude/kimi.md) | claude-code を起動し、kimi のコードモデルに接続します。 |
| [x claude moonshot](/ja/mod/claude/moonshot.md) | claude-code を起動して Moonshot AI モデルに接続します。 |
| [x claude zhipu](/ja/mod/claude/zhipu.md) | claude-code を起動して zhipu モデルに接続する。 |
| [x claude siliconflow](/ja/mod/claude/siliconflow.md) | claude-code を起動し、SiliconCloud API モデルに接続します。 |
| [x claude doubao](/ja/mod/claude/doubao.md) | claude-code を起動して doubao モデルに接続します。 |
| [x claude ali](/ja/mod/claude/ali.md) | claude-code を起動して Aliyun Bailian モデルに接続する。 |
| [x claude baidu](/ja/mod/claude/baidu.md) | claude-code を起動し、Baidu Qianfan モデルに接続します。 |
| [x claude tencent](/ja/mod/claude/tencent.md) | claude-code を起動して Tencent Cloud モデルに接続します。 |
| [x claude mthreads](/ja/mod/claude/mthreads.md) | claude-code を起動して MOORE THREADS モデルに接続する。 |
| [x claude minimax](/ja/mod/claude/minimax.md) | claude-code を起動し、MiniMax モデルに接続します。 |
| [x claude skill](/ja/mod/claude/skill.md) | Claude の Skill を管理 |
| [x claude statusline](/ja/mod/claude/statusline.md) | Claude Code のステータスラインコンポーネントを管理する（`x theme statusline` と同等） |
| [x claude usage](/ja/mod/claude/usage.md) | トークン使用量とコストを分析する |
| [x claude session](/ja/mod/claude/session.md) | ローカル Claude Code セッションを管理する |
| [x claude create](/ja/mod/claude/create.md) | Claude Code のプラグイン、Skill、フックなどの作成を初期化する |
| [x claude setting](/ja/mod/claude/setting.md) | Claude Code のローカル設定ファイルを管理する |
| [x claude attribution](/ja/mod/claude/attribution.md) | AI 生成コンテンツの帰属設定を管理 |

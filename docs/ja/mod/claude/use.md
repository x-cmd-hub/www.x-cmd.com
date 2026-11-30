---
url: /ja/mod/claude/use.md
---
# x claude use

claude-code が指定したサードパーティのモデルプロバイダーを使用するように設定する


::: tip `use` コマンドを使って claude-code をサードパーティのモデルプロバイダーに切り替えます（例: DeepSeek、Kimi など）。
このコマンドは ~/.claude/settings.json を変更して、適切な環境変数を設定します。

対応プロバイダー: ds/deepseek, kimi, mm/minimax, mt/mthreads, glm/zhipu, sili, openrouter, doubao, ali, baidu, tencent, custom/other



適切な方法を選んでください:
- 必要に応じて異なるモデルを使いたい場合は、`x claude mm`（MiniMax）、`x claude glm`（Zhipu）、`x claude or`（OpenRouter）などのコマンドを使います。これらのコマンドは対応するモジュールから api key を取得し、claude-code を直接起動します
- `claude` コマンドで特定のプロバイダーを常に使いたい場合（例: `claude` 実行時は常に Zhipu glm）は `x claude use glm` を使います。~/.claude/settings.json に設定を書き込みます
- 現在のプロジェクトだけで特定のプロバイダーを使いたい場合は `x claude use --project glm` を使います。現在のプロジェクトの .claude/settings.local.json に設定を書き込みます
:::


## 使用例

claude-code を DeepSeek V4 モデルを使用するように設定する（グローバル）

```sh
x claude use ds
```

現在のプロジェクトに Zhipu glm モデルを使う（プロジェクトレベルのみ）

```sh
x claude use --project glm
```

現在のプロジェクトで MiniMax モデルを使用する (プロジェクトレベルのみ)

```sh
x claude use --project mm
```

claude-code を Xiaomi Token Plan を使用するように設定する

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

claude-code がローカル ollama サービスを gpt-oss:20b モデルで使用するように設定する

```sh
x claude use other "http://localhost:11434" "ollama" "gpt-oss:20b"
```

## 使用方法

```sh
x claude use [FLAGS] <#1> <#2> <#3> <#4> <#5>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデルプロバイダー名<br>`ds` &#124; `deepseek` &#124; `kimi` &#124; `mm` &#124; `minimax` ... |
| `#2` | カスタム API エンドポイントの URL |
| `#3` | API キー |
| `#4` | モデル名 |
| `#5` | 高速モデル名（省略時はモデル名） |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--project`, `-p` | グローバルではなく、プロジェクトレベルの settings.local.json (.claude/settings.local.json) に設定を書き込む |

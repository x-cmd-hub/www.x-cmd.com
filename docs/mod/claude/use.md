---
url: /mod/claude/use.md
---
# x claude use

Configure claude-code to use a specified third-party model provider


::: tip Use the `use` command to switch claude-code to a third-party model provider (e.g., DeepSeek, Kimi, etc.).
This command modifies ~/.claude/settings.json to set the appropriate environment variables.

Supported providers: ds/deepseek, kimi, mm/minimax, mt/mthreads, glm/zhipu, sili, openrouter, doubao, ali, baidu, tencent, custom/other



Choosing the right approach:
- For on-demand use with different models, use commands like `x claude mm` (MiniMax), `x claude glm` (Zhipu), `x claude or` (OpenRouter), etc. These commands fetch the API key from the corresponding module and run claude-code directly
- If you want the `claude` command to permanently use a specific provider (e.g., always use Zhipu glm when running `claude`), use `x claude use glm`, which writes the configuration to ~/.claude/settings.json
- If you only want to use a specific provider for the current project, use `x claude use --project glm`, which writes the configuration to .claude/settings.local.json in the current project
:::


## Examples

Configure claude-code to use the DeepSeek V4 model (global)

```sh
x claude use ds
```

Use Zhipu glm model for the current project (project-level only)

```sh
x claude use --project glm
```

Use MiniMax model for the current project (project-level only)

```sh
x claude use --project mm
```

Configure claude-code to use Xiaomi Token Plan

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

Configure claude-code to use the local ollama service with the gpt-oss:20b model

```sh
x claude use other "http://localhost:11434" "ollama" "gpt-oss:20b"
```

## Usage

```sh
x claude use [FLAGS] <#1> <#2> <#3> <#4> <#5>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Model provider name<br>`ds` &#124; `deepseek` &#124; `kimi` &#124; `mm` &#124; `minimax` ... |
| `#2` | Custom API endpoint URL |
| `#3` | API key |
| `#4` | Model name |
| `#5` | Fast model name (optional, defaults to model name) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--project`, `-p` | Write configuration to project-level settings.local.json (.claude/settings.local.json) instead of global |

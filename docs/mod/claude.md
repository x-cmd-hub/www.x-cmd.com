---
url: /mod/claude.md
---
# x claude

claude-code is a terminal-based AI programming agent developed by Anthropic.

Powered by Claude Opus or Sonnet models, it enables semantic codebase search, patch generation, command execution, and Git operations through natural language.

It supports sub-agent workflows for parallelized tasks and enhances developer productivity directly from the command line.

Project: https://github.com/anthropics/claude-code


::: tip x-cmd provides multiple ways to run claude-code with third-party models:
- On-demand: Use commands like `x claude mm` (MiniMax), `x claude glm` (Zhipu), `x claude or` (OpenRouter) to fetch the API key from the corresponding module and run claude-code directly
- Global config: Use `x claude use glm` to write configuration to ~/.claude/settings.json, then running `claude` directly will use that model
- Project config: Use `x claude use --project glm` to write configuration to .claude/settings.local.json in the current project, affecting only that project
:::


## Examples

Use Claude Code

```sh
x claude
```

Launch the FZF app to interactively browse and manage local sessions

```sh
x claude sess
```

Remove Claude Code's automatic Co-Author signature from commits

```sh
x claude attribution rm
```

Set up the Claude Code statusline using the el theme (default)

```sh
x claude stl setup
```

Show token usage and costs for the last 7 days

```sh
x claude usage
```

Launch claude-code and connect to the DeepSeek V4 model.

```sh
x claude ds
```

Configure claude-code to use the MiniMax Coding Plan

```sh
x claude use minimax
```

Configure claude-code to use Xiaomi Token Plan

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

## Usage

```sh
x claude [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yolo` | Automatically approve all operations (alias for --dangerously-skip-permissions) |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claude use](/mod/claude/use.md) | Configure claude-code to use a specified third-party model provider |
| [x claude unuse](/mod/claude/unuse.md) | Remove third-party model provider configuration from claude-code and revert to default Anthropic API |
| [x claude openrouter](/mod/claude/openrouter.md) | Launch claude-code and access AI models via OpenRouter |
| [x claude deepseek](/mod/claude/deepseek.md) | Launch claude-code and connect to the DeepSeek model. |
| [x claude kimi](/mod/claude/kimi.md) | Launch claude-code and connect to the kimi code model. |
| [x claude moonshot](/mod/claude/moonshot.md) | Launch claude-code and connect to the Moonshot AI model. |
| [x claude zhipu](/mod/claude/zhipu.md) | Launch claude-code and connect to the zhipu model. |
| [x claude siliconflow](/mod/claude/siliconflow.md) | Launch claude-code and connect to the SiliconCloud API model. |
| [x claude doubao](/mod/claude/doubao.md) | Launch claude-code and connect to the doubao model. |
| [x claude ali](/mod/claude/ali.md) | Launch claude-code and connect to the Aliyun Bailian model. |
| [x claude baidu](/mod/claude/baidu.md) | Launch claude-code and connect to the Baidu Qianfan model. |
| [x claude tencent](/mod/claude/tencent.md) | Launch claude-code and connect to the Tencent Cloud model. |
| [x claude mthreads](/mod/claude/mthreads.md) | Launch claude-code and connect to the MOORE THREADS model. |
| [x claude minimax](/mod/claude/minimax.md) | Launch claude-code and connect to the MiniMax model. |
| [x claude skill](/mod/claude/skill.md) | Manage Claude skills |
| [x claude statusline](/mod/claude/statusline.md) | Manage the status line component for Claude Code (equivalent to `x theme statusline`) |
| [x claude usage](/mod/claude/usage.md) | Analyze token usage and costs |
| [x claude session](/mod/claude/session.md) | Manage local Claude Code sessions |
| [x claude create](/mod/claude/create.md) | Initialize creation of plugins, skills, hooks, etc. for Claude Code |
| [x claude setting](/mod/claude/setting.md) | Manage Claude Code local settings configuration file |
| [x claude attribution](/mod/claude/attribution.md) | Manage AI-generated content attribution configuration |

---
url: /mod/buse.md
---
# x buse

browser-use allows users to control the browser using natural language via AI, automatically translating user instructions into browser actions without writing complex code.

Project source: https://github.com/browser-use/browser-use


::: tip You need at least one valid AI model API key (such as from OpenAI, Gemini, Grok, or DeepSeek), and the key must be configured before use. For example:
- Using configuration commands:
  - x gemini --cfg set apikey=xxx
  - x openai --cfg set apikey=xxx
- Or by setting environment variables:
  - export GOOGLE_API_KEY=xxx
  - export OPENAI_API_KEY=xxx
:::


## Examples

Launch the interactive terminal UI where you can control the browser using natural language commands

```sh
x buse
```

Initialize buse module configuration through interactive prompts

```sh
x buse --init
```

Execute a single task directly without entering interactive mode

```sh
x buse -p "Search for OpenAI documentation and take a screenshot"
```

Specify the use of the GPT model

```sh
x buse --model gpt-5-mini
```

## Usage

```sh
x buse [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--model` |  | Model to use (e.g., gpt-4o, gemini-2.0-flash) |
| `--window-width` |  | Browser window width |
| `--window-height` |  | Browser window height |
| `--user-data-dir` |  | Path to Chrome user data directory |
| `--profile-directory` |  | Specify which profile within the user data directory |
| `--cdp-url` |  | Connect to existing Chrome via CDP URL |
| `--prompt`, `-p` |  | Run a single task via prompt |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--debug` | Enable verbose startup logging |
| `--headless` | Run browser in headless mode |
| `--mcp` | Run as MCP server (exposes JSON RPC via stdin/stdout) |
| `--version` | Print browser-use version |
| `--install` | Install browser-use, the Chromium browser, and all required system dependencies. |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x buse init](/mod/buse/init.md) | Initialize buse module configuration through interactive prompts |
| [x buse cfg](/mod/buse/cfg.md) | Manage configuration files and preferences related to the buse module |
| [x buse cur](/mod/buse/cur.md) | Manage default values for the current buse session |

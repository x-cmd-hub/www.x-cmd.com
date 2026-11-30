---
url: /mod/codex.md
---
# x codex

codex is a terminal-based AI programming assistant developed by OpenAI.

It connects to the OpenAI API to understand your local codebase, execute shell commands, generate patches, and assist with development tasks through conversational prompts.

With support for secure execution, approval strategies, and contextual code understanding, codex enhances the developer experience by bringing powerful AI assistance directly to your terminal.

Project: https://github.com/openai/codex

## Examples

Start interactive chat mode

```sh
x codex
```

Generate code using natural language prompt

```sh
x codex e "用 Rust 实现冒泡排序"
```

Execute a command described in natural language

```sh
x codex e "显示当前目录文件大小，并按大小排序"
```

Log in to Codex with a given API key

```sh
x codex login --api-key "OPENAI_API_KEY"
```

Run Codex with a specific model

```sh
x codex --model gpt-4.1
```

Run generated commands in a read-only sandbox

```sh
x codex --sandbox read-only
```

Enable full-auto mode (ask for approval only on failure)

```sh
x codex --full-auto
```

Enable web search and query the latest Rust async libraries

```sh
x codex --search "最新的 Rust async 库"
```

Inject the skill mechanism into the user-level Codex environment

```sh
x codex skill
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x codex deepseek](/mod/codex/deepseek.md) | Launch codex and connect to the DeepSeek model. |
| [x codex kimi](/mod/codex/kimi.md) | Launch codex and connect to the kimi k2 model. |
| [x codex zhipu](/mod/codex/zhipu.md) | Launch codex and connect to the zhipu model. |
| [x codex minimax](/mod/codex/minimax.md) | Launch codex and connect to the MiniMax model. |
| [x codex doubao](/mod/codex/doubao.md) | Launch codex and connect to the doubao model. |
| [x codex skill](/mod/codex/skill.md) | Manage skill mechanism in user-level Codex |

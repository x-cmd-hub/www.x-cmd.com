---
url: /mod/llmf.md
---
# x llmf

Run local large language models based on llamafile, zero dependencies, zero configuration.



Key features:
- Start local API server (serve) with OpenAI-compatible interface
- CLI mode (cli) for quick text generation
- Interactive chat (chat) with multi-turn conversation
- Model management (model) with download/import/export/query
- Text tokenization (tokenize) to analyze token count



Supported formats: GGUF, llamafile


::: tip Usage tips:
1. Run 'x llmf init' for interactive first-time setup
2. Use 'x llmf serve --nobrowser' to start API service
3. Use '@l' shortcut in terminal for chat
4. Models are stored in ~/.x-cmd/data/llmf/model/
:::


## Examples

Example: interactive initialization

```sh
x llmf init
```

Example: start API server

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

Example: quick text generation

```sh
x llmf cli -p 'Write a Python function'
```

Example: list local models

```sh
x llmf model ls
```

Example: download specific model

```sh
x llmf model download llava/v1.5-7b/q4_k.gguf
```
# Introduction



llmf (LLM file) is a management tool for downloading and managing commonly used large language models, with the following objectives:


- Download and manage large language models
- Run LLM using llamafile (llama.cpp provides both backend service and client running modes)
- Provide models for other local language model runners, such as catai



TODO:


- Download the optimal version of llama.cpp based on the user's local graphics card hardware situation

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x llmf serve](/mod/llmf/serve.md) | Start API server mode with OpenAI-compatible HTTP interface |
| [x llmf cli](/mod/llmf/cli.md) | Command line interface mode for quick one-off text generation |
| [x llmf chat](/mod/llmf/chat.md) | Chat mode for multi-turn conversation via OpenAI-compatible API |
| [x llmf model](/mod/llmf/model.md) | Local model management with download, import, export, and query |
| [x llmf tokenize](/mod/llmf/tokenize.md) | Text tokenization, analyze token count and details |
| [x llmf init](/mod/llmf/init.md) | Interactive initialization wizard for default model and settings |
| [x llmf --cfg](/mod/llmf/--cfg.md) | Configuration management for persistent settings |
| [x llmf --cur](/mod/llmf/--cur.md) | Current session default value management (temporary override) |

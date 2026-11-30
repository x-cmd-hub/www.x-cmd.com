---
url: /mod/agent/chat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> chat

Launch interactive AI chat with session reuse and workspace binding


::: tip chat is an interactive conversation mode that launches the native AI tool interface
Ideal for multi-turn communication, clarification, and real-time exploration
:::

::: tip
--workspace binds a working directory; AI launches there and reads AGENTS.md

--reference-workspace references external workspace as read-only context
:::


## Examples

Example: Start interactive AI chat

```sh
x agent chat
```

Example: Start chat inside a workspace

```sh
x agent chat --workspace ./myproject
```

Example: Disable thinking mode to save tokens

```sh
x agent chat --no-thinking
```

## Usage

```sh
x agent chat [OPTIONS] [FLAGS] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | Optional initial prompt sent before entering the interactive interface |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--harness` |  | Specify AI tool (override default config) |
| `-f`, `--file` |  | Attach file to initial prompt (can be used multiple times) |
| `--workspace` |  | Bind working directory; AI launches there and reads context |
| `--reference-workspace` |  | Reference external workspace as read-only context |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--pipe` | Read content from stdin/pipe to append to initial prompt |
| `--no-thinking` | Skip AI thinking process, output result directly (save tokens) |

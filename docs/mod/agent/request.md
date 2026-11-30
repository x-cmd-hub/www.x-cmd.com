---
url: /mod/agent/request.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> request

Single-shot non-interactive AI task — auto-runs commands, edits files, and exits after processing the prompt


::: tip request vs job:
- request: One-off Q&A, e.g. "explain code", "generate regex"


- job: Complex long-term tasks with auto-iteration, e.g. "refactor entire module"
:::

::: tip Security and permission warning:
`x agent request` is designed for unattended execution and enables auto-execution permissions for the AI tool:


- Claude: `--dangerously-skip-permissions`
- Codex: `--dangerously-bypass-approvals-and-sandbox`
- Cursor/Gemini/Kimi etc.: corresponding yolo / auto-approve modes



This means the AI will run commands, read/write files, and modify code **without asking for confirmation**.



Recommended only in isolated environments, containers, CI, or backed-up local projects.
:::


## Examples

Example: One-off Q&A — explain code

```sh
x agent request "Explain this code"
```

Example: Specific AI tool + attach code file for review

```sh
x agent request --harness claude --file main.py "Review and suggest improvements"
```

Example: Attach multiple files to generate API docs

```sh
x agent request -f api.ts -f types.ts "Generate API documentation"
```

Example: Generate content and save to file (force overwrite)

```sh
x agent request --output result.md --overwrite "Write a README"
```

Example: Request JSON output for script parsing

```sh
x agent request --json "List all exported functions in this module"
```

Example: Bind working directory, AI can read/write project files

```sh
x agent request --workspace ./myproject "Analyze codebase structure"
```

Example: Simple conversion, skip thinking to save tokens

```sh
x agent request --no-thinking "Convert 2024-01-15 to Unix timestamp"
```

Example: Read-only analysis, no file modification or command execution

```sh
x agent request --tool read-only --file main.py "Explain how this module works"
```

Example: Allow file read/write, but no command execution

```sh
x agent request --tool read-write --workspace ./myproject "Refactor the config loader"
```

Example: Pipe input + AI analysis

```sh
echo "Error log content" | x agent request --pipe "Analyze this error"
```

## Usage

```sh
x agent request [OPTIONS] [FLAGS] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | Prompt content, supports natural language task description |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--harness` |  | Specify AI tool (override default config) |
| `-f`, `--file` |  | Attach file to prompt; file content is injected into the prompt (can be used multiple times) |
| `-o`, `--output` |  | Save AI response to specified file; use with --overwrite to force replace |
| `--tool` |  | Coarse-grained restriction of what the AI can do. Default 'all' means no restriction.

Only supported by x-chat and claude harnesses; other harnesses ignore it with a warning.

Available values:
- all: no restriction (default), keeps each harness's original auto-execution permissions
- read-only: read/search only (read files, grep/glob, web search); no file modification, no command execution
- read-write: read-only + file read/write; no command execution |
| `--stdout-file` |  | Capture AI execution stdout to file |
| `--stderr-file` |  | Capture AI execution stderr to file |
| `--timeout` |  | Request timeout in seconds, 0 means no timeout |
| `--workspace` |  | Bind working directory, enable state memory; AI can create/read state files there |
| `--session-desc` |  | Custom description for the current session |
| `--reference-workspace` |  | Reference external workspace as read-only context; external directory is not modified |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--overwrite` | Force overwrite existing output file (use with --output) |
| `--debug` | Output raw JSON and event logs for troubleshooting |
| `--json` | Request JSON formatted output from AI for script parsing |
| `--pipe` | Read content from stdin/pipe to append to prompt |
| `--new-workspace-session` | Bind workspace but create a new session per request |
| `--no-thinking` | Skip AI thinking process, output result directly (save tokens) |

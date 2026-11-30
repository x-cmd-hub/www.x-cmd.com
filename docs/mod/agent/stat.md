---
url: /mod/agent/stat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> stat

[Experimental] Extract per-turn cost & efficiency statistics from AI agent session logs


::: tip ⚠️ Experimental feature
Command name, subcommand structure, and output field formats may change in future releases — do not use in production scripts.

Feedback welcome at https://github.com/x-cmd/x-cmd
:::

::: tip stat extracts per-turn structured statistics from AI agent session logs for cost accounting and efficiency review.
A turn = from the user sending a message to the AI completing its full response (including tool-call loops).

Each turn yields 12 fields: input/output/thinking/cache token counts, API call count, human wait duration, human_ratio, human_message (human prompt text, a semantic anchor for grouping by task type), etc.
:::

::: tip Pick output format by audience:
text   human-readable: summary + model usage + referenced turns + anomalies + highlights (default)

  brief  human, compact: one-screen summary + labelled anomalies + trends, for terminal/chat windows

  tsv    for AI agents: header + tab-separated, full per-turn fields, for awk/Excel

  json   for AI agents: JSON array, full per-turn fields, for jq/scripts
:::

::: tip Two ways to locate a session (mutually exclusive):
&lt;file&gt;          pass the JSONL file path directly

  --session-id    pass a session UUID, auto-resolved under ~/.claude/projects/

                  searches the cwd-derived project first, then all projects
:::

::: tip
Cost estimates are in CNY. Built-in pricing covers Claude / DeepSeek / GLM / MiniMax mainstream models.
:::

::: tip The cross subcommand provides cross-session statistics — parses multiple session JSONLs at once, emitting per-turn data.
Adds a session_id column (for traceability) beyond parse's columns; only supports tsv / json (no text / brief).

AI Agents consume the tsv output, classify by task via human_message, then aggregate with awk.

Session selection: --session-id id1,id2,... (specific sessions) or --all (all sessions, with optional --since / --until / --project filters).
:::

::: tip
The pricing subcommand outputs the built-in model pricing table (CNY/million tokens). AI Agents call pricing to get unit prices, then multiply by cross token data to estimate costs.
:::


## Examples

Example: Parse a Claude Code session by UUID (human-readable report)

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

Example: Parse a JSONL file by path

```sh
x agent stat parse claude ~/.claude/projects/-Users-me-proj/session.jsonl
```

Example: Compact summary for feeding as AI agent context

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

Example: Export TSV for Excel/awk processing

```sh
x agent stat parse claude --session-id <uuid> --format tsv > stats.tsv
```

Example: Show all turns (default shows only those referenced)

```sh
x agent stat parse claude --session-id <uuid> --all
```

Example: Cross-session stats — get all turns from last 30 days as TSV; AI Agent groups by human_message for task-level aggregation

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

Example: Cross-session stats — specify multiple session UUIDs, JSON output

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

Example: Cross-session stats — filter by project, awk aggregate by model

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --format tsv | tail -n +2 | awk -F'\t' '{input[$2]+=$3; output[$2]+=$4} END{for(m in input) printf "%s\t%d\t%d\n",m,input[m],output[m]}'
```

Example: Output built-in model pricing table (CNY/million tokens) for AI Agent cost calculation

```sh
x agent stat pricing --format tsv
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x agent stat parse](#x-agent-stat-parse) | Parse AI agent session log, extract per-turn statistics |
| [x agent stat cross](#x-agent-stat-cross) | Cross-session statistics — parse multiple Claude Code sessions into a single per-turn data stream with a session_id column, for AI Agent task-level aggregation by human_message |
| [x agent stat pricing](#x-agent-stat-pricing) | Output built-in model pricing table (CNY/million tokens) for AI Agent cross-session cost calculation |


### x agent stat parse

Parse AI agent session log, extract per-turn statistics


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x agent stat parse claude](#x-agent-stat-parse-claude) | Parse Claude Code session JSONL file |


### x agent stat parse claude

Parse Claude Code session JSONL file


- **Examples**:

Example: Parse by UUID (most common, auto-locates file)

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

Example: Parse by file path

```sh
x agent stat parse claude ./session.jsonl
```

Example: Compact summary for AI consumption

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

Example: JSON output + jq to extract per-turn models

```sh
x agent stat parse claude --session-id <uuid> --format json | jq '.[].model'
```

Example: Incremental parse (skip first 1MB)

```sh
x agent stat parse claude --session-id <uuid> --offset 1048576
```

Example: Show all turns (incl. housekeeping)

```sh
x agent stat parse claude --session-id <uuid> --all
```

Example: Hide human prompts (code, secrets, etc.) when sharing/exporting output

```sh
x agent stat parse claude --session-id <uuid> --format tsv --no-human-message
```

- **Usage**:

```sh
x agent stat parse claude [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Claude Code session JSONL file path (alternative to --session-id) |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--session-id` |  | Claude Code session UUID, auto-resolved under ~/.claude/projects/ (alternative to &lt;file&gt;) |
| `--offset` |  | Byte offset for incremental parsing (skip already-processed bytes) |
| `--format` |  | Output format |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | Show all turns in the detail table (default shows only those referenced by anomalies/highlights) |
| `--no-human-message` | Suppress the human_message field (tsv empty cell, json null; column/field structure unchanged). Use when sharing/exporting output — human prompts may contain code, secrets, or business text. |


### x agent stat cross

Cross-session statistics — parse multiple Claude Code sessions into a single per-turn data stream with a session_id column, for AI Agent task-level aggregation by human_message


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x agent stat cross claude](#x-agent-stat-cross-claude) | Parse multiple Claude Code session JSONL files, output per-turn statistics with session_id. Only tsv / json formats (no human-readable report); designed for AI Agent consumption. |


### x agent stat cross claude

Parse multiple Claude Code session JSONL files, output per-turn statistics with session_id. Only tsv / json formats (no human-readable report); designed for AI Agent consumption.


- **Examples**:

Example: All turns from last 30 days as TSV; AI Agent groups by human_message for task-level aggregation

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

Example: Multiple sessions as JSON

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

Example: Filter by project + time

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --since 1778700000 --format tsv
```

Example: Hide human prompts when sharing output

```sh
x agent stat cross claude --all --format tsv --no-human-message
```

- **Usage**:

```sh
x agent stat cross claude [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--session-id` |  | Comma-separated session UUIDs (alternative to --all) |
| `--since` |  | Unix epoch seconds; only sessions with first timestamp &gt;= this value (requires --all) |
| `--until` |  | Unix epoch seconds; only sessions with first timestamp &lt; this value (requires --all) |
| `--project` |  | Filter by exact project directory name (requires --all). Directory name = subdirectory under ~/.claude/projects/ (cwd with / replaced by -) |
| `--format` |  | Output format (tsv / json only; text / brief not supported) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | Include all sessions under ~/.claude/projects/ (alternative to --session-id) |
| `--no-human-message` | Suppress the human_message field (tsv empty cell, json null; column/field structure unchanged). Use when sharing/exporting output — human prompts may contain code, secrets, or business text. |


### x agent stat pricing

Output built-in model pricing table (CNY/million tokens) for AI Agent cross-session cost calculation


- **Examples**:

Example: Output pricing table as TSV for awk or AI Agent reference

```sh
x agent stat pricing --format tsv
```

Example: Output pricing table as JSON

```sh
x agent stat pricing --format json
```

- **Usage**:

```sh
x agent stat pricing [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--format` |  | Output format |

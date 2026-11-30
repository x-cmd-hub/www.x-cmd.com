---
url: /mod/install/--search.md
---
# x install --search

[EXPERIMENTAL] Search for software and skills across multiple package sources and skill platforms

## Examples

Search for software and skills matching "ppt" across all sources

```sh
x install --search ppt
```

Search for PDF-related software in package sources only

```sh
x install --search --package pdf
```

Search for PPT-related skills in skill platforms only

```sh
x install --search --skill ppt
```

Search and output results in JSON format

```sh
x install --search --json ppt
```

## Usage

```sh
x install --search [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Search keyword |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--package` | Search only in package sources (apt, brew, pixi, npm, etc.) |
| `--skill` | Search only in skill platforms (skills.sh, clawhub.ai, etc.) |
| `--json` | Output in JSON format (for AI Agent) |
| `--tsv` | Output in TSV format |
| `--csv` | Output in CSV format |

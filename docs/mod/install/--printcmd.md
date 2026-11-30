---
url: /mod/install/--printcmd.md
---
# x install --printcmd

Print only the installation commands for a software (without executing)

## Examples

Print installation commands for bun

```sh
x install --printcmd bun
```

Output bun install commands in JSON format

```sh
x install --printcmd --json bun
```

## Usage

```sh
x install --printcmd|--dry-run [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Software name to query |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | Output in JSON format (for AI Agent) |
| `--yml` | Output in YAML format |

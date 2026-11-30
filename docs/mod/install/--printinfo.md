---
url: /mod/install/--printinfo.md
---
# x install --printinfo

Print detailed information and all installation methods for a software (without executing)

## Examples

Print detailed information and all installation methods for a bun

```sh
x install --printinfo bun
```

Output bun detailed info and all methods in JSON format

```sh
x install --printinfo --json bun
```

## Usage

```sh
x install --printinfo|--cat [FLAGS] <#1>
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

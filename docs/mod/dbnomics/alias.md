---
url: /mod/dbnomics/alias.md
---
# x dbnomics alias

View pre-defined indicator alias table

## Examples

Example: List all pre-defined aliases

```sh
x dbnomics alias
```

Example: Search CPI-related aliases

```sh
x dbnomics alias cpi
```

Example: Output in CSV format, suitable for spreadsheets or scripting

```sh
x dbnomics alias --csv
```

## Usage

```sh
x dbnomics alias [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Search keyword (optional) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | Output in CSV format |
| `--tsv` | Output in TSV format |
| `--json` | Output in JSON format |

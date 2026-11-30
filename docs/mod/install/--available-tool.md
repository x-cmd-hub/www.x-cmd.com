---
url: /mod/install/--available-tool.md
---
# x install --available-tool

Query available package managers in current environment

## Examples

List all supported package managers (including not-yet-installed)

```sh
x install --available-tool
```

List only installed package managers

```sh
x install --available-tool --installed
```

## Usage

```sh
x install --available-tool [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--installed` | Show only installed package managers |
| `--printname` | Print only tool names |
| `--tsv` | Output in TSV format |
| `--csv` | Output in CSV format |
| `--app` | View in interactive app mode |

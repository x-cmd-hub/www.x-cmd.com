---
url: /mod/pkg/ll.md
---
# x pkg ll

List all available packages in metadata

## Examples

List all available packages

```sh
x pkg ll
```

Output all packages in CSV format

```sh
x pkg ll --csv
```

Filter packages matching 'jq'

```sh
x pkg ll --filter jq
```

## Usage

```sh
x pkg ll [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | Output package list in CSV format |
| `--filter` | Filter package list by keyword (fuzzy match) |

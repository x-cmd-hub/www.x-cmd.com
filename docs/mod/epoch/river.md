---
url: /mod/epoch/river.md
---
# x epoch river

A few coordinates on the river of time

## Examples

Example: Print reference years with their epoch values (TSV when piped, auto-aligned on tty)

```sh
x epoch river
```

Example: pipe to column for a table (--tsv = -s $'\t')

```sh
x epoch river | x column -t --tsv
```

## Usage

```sh
x epoch river
```
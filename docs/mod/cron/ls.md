---
url: /mod/cron/ls.md
---
# x cron ls

List all jobs in the current namespace (TSV: name pattern desc once last_start last_end last_status last_exit_code cmd)


::: tip
TSV output, pipe-friendly; combine with x cron ls &#124; grep to filter jobs
:::


## Usage

```sh
x cron ls|list [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | Specify the namespace (default DEFAULT) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--tsv` | Output in TSV format |
| `--auto` | Auto-detect output format |

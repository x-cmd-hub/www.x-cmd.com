---
url: /mod/worker/ls.md
---
# x worker ls

List all workers


::: tip TSV by default. Columns are: name (worker name), pid (process ID), fingerprint (process fingerprint), stime (start epoch), state (ongoing / done).
Use --json or --yml for structured output.
:::


## Usage

```sh
x worker ls [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | Specify namespace |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--tsv` | Output in TSV format |
| `--json` | Output in JSON format |
| `--yml` | Output in YAML format |

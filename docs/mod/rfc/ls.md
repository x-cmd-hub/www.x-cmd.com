---
url: /mod/rfc/ls.md
---
# x rfc ls

List all RFC documents


::: tip
Pipe through grep/awk/jq? The default output is TSV
:::

::: tip
Importing into Excel/pandas for analysis? Pass --csv for CSV
:::

::: tip
Want to browse interactively in the tty? Just omit the flag — TUI is the tty default
:::


## Examples

Output CSV for Excel/pandas import

```sh
x rfc ls --csv
```

Open interactive TUI for browsing in tty

```sh
x rfc ls --app
```

## Usage

```sh
x rfc ls [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | Output as CSV (for spreadsheet or pandas import) |
| `--tsv` | Output as TSV — default for piped use, kept explicit for clarity |
| `--app` | Open the interactive TUI (also the tty default) |

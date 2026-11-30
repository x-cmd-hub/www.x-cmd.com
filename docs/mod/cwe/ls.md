---
url: /mod/cwe/ls.md
---
# x cwe ls

Stream every cached CWE row. TTY → fzf picker; pipe → TSV. Auto-refreshes if cache is stale (&gt;30 days).

## Examples

Auto: fzf picker if stdout is a TTY, raw TSV if piped; auto-refreshes cache if older than 30 days

```sh
x cwe ls
```

Force raw TSV (good for piping to awk/grep/fzf --filter)

```sh
x cwe ls --tsv
```

Stream every row as human-readable blocks

```sh
x cwe ls --yml
```

Stream every row as JSON (one record per line)

```sh
x cwe ls --json
```

Stream every row as CSV

```sh
x cwe ls --csv
```

Pretty fixed-width table (header + aligned columns)

```sh
x cwe ls --table
```

Force interactive fzf picker (preview pane = full record)

```sh
x cwe ls fz
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cwe ls fz](#x-cwe-ls-fz) | Interactive fzf picker (preview pane = full record) |


### x cwe ls fz

Interactive fzf picker (preview pane = full record)


- **Usage**:

```sh
x cwe ls fz|--fz
```
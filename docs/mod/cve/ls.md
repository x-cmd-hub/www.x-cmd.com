---
url: /mod/cve/ls.md
---
# x cve ls

Stream every cached CVE row. TTY → fzf picker; pipe → TSV. Auto-refreshes this year + last year if stale (&gt;1h).

## Examples

Auto: fzf picker if stdout is a TTY, raw TSV if piped; auto-refreshes this year + last year if older than 1h

```sh
x cve ls
```

Force raw TSV (good for piping to awk/grep/fzf --filter)

```sh
x cve ls --tsv
```

Stream every row as human-readable blocks

```sh
x cve ls --yml
```

Stream every row as JSON (one record per line)

```sh
x cve ls --json
```

Stream every row as CSV

```sh
x cve ls --csv
```

Pretty fixed-width table (header + aligned columns)

```sh
x cve ls --table
```

Force interactive fzf picker (with --yml preview pane)

```sh
x cve ls fz
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cve ls fz](#x-cve-ls-fz) | Interactive fzf picker (preview pane = x cve info --yml &lt;id&gt;) |


### x cve ls fz

Interactive fzf picker (preview pane = x cve info --yml &lt;id&gt;)


- **Usage**:

```sh
x cve ls fz|--fz
```
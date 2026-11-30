---
url: /mod/eget/parse.md
---
# x eget parse

Read raw release JSON from stdin, emit per-asset rows (stdin-only operator)


::: tip Pure pipe operator: reads release JSON from stdin (GitHub / GitLab / Codeberg), performs no API call.
Input can come from `x eget asset --json`, `x eget lsasset --json`, or `curl .../releases/<tag>`.

Three shapes:
  - `--tsv`  →  `name\turl\tsize\tdigest` rows (header + one line per asset)
  - `--json` →  release object passthrough (strips the release-report envelope), feeds into `x eget classify` or jq
  - `--yml`  →  `{release-report: {collectedAt, release: ...}}` envelope, for stat-tool aggregation

Default `auto`: when stdout is a tty uses `--tty` (headered table), otherwise `--tsv`.
:::

::: tip
Pairs with `x eget classify` as two basic operators — `parse` extracts the shape, `classify` labels each asset; together they cover every downstream that needs release JSON.
:::


## Examples

Extract asset JSON into a 4-column TSV

```sh
x eget asset BurntSushi/ripgrep --json | x eget parse --tsv
```

curl raw release + jq extracts names (parse strips envelope in the middle)

```sh
curl -sL https://api.github.com/repos/jqlang/jq/releases/latest | x eget parse --json | jq '.assets[].name'
```

yml envelope output (with collectedAt), for stat-tool aggregation

```sh
< release.json x eget parse --yml
```

## Usage

```sh
x eget parse [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | Output the release object (envelope stripped) as single-line JSON |
| `--tsv` | Output 4-column TSV: `name \t url \t size \t digest` (with header) |
| `--yml` | Output the `{release-report: {collectedAt, release}}` envelope as yml |
| `--tty` | Default when stdout is a tty: 4-column headered table |
| `--auto` | Auto-pick tty or tsv based on stdout |

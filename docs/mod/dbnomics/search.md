---
url: /mod/dbnomics/search.md
---
# x dbnomics search

Full-text search datasets


::: tip
Search results are often imprecise. Prefer provider → dataset → series path to find data.
:::


## Examples

Example: Search for GDP France

```sh
x dbnomics search "GDP France"
```

Example: Output search results in JSON for programmatic use

```sh
x dbnomics search --json "unemployment"
```

## Usage

```sh
x dbnomics search [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Search query |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--limit` | Number of items to return (max 100) |
| `--offset` | Number of items to skip |

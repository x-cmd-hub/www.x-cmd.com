---
url: /mod/dbnomics/dataset.md
---
# x dbnomics dataset

Query datasets

## Examples

Example: List all ECB datasets

```sh
x dbnomics dataset ECB
```

Example: Limit to 20 datasets

```sh
x dbnomics dataset --limit 20 ECB
```

Example: Get ECB/CIS dataset details

```sh
x dbnomics dataset ECB CIS
```

## Usage

```sh
x dbnomics dataset [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Provider code |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--limit` | Number of items to return |
| `--offset` | Number of items to skip |

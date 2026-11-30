---
url: /mod/dbnomics/series.md
---
# x dbnomics series

Query time series

## Examples

Example: List all series in ECB/CIS dataset

```sh
x dbnomics series ECB CIS
```

Example: Include observations

```sh
x dbnomics series --observations ECB CIS
```

Example: Get observations for a specific series

```sh
x dbnomics series --observations ECB CIS A.S0.N.F_CEC_CGG_D0.F
```

## Usage

```sh
x dbnomics series [FLAGS] <#1> <#2> <#3>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Provider code |
| `#2` | Dataset code |
| `#3` | Series code (optional) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--observations` | Return observations |
| `--facets` | Return dimension facets |
| `--no-metadata` | Do not return metadata |
| `--format` | Output format (json, csv) |
| `--align-periods` | Align periods across all series |
| `--dimensions` | JSON dimensions filter object |
| `--q` | Full-text search query |
| `--limit` | Number of items to return (max 1000) |
| `--offset` | Number of items to skip |

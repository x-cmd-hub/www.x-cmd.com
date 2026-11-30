---
url: /mod/dbnomics/lastupdate.md
---
# x dbnomics lastupdate

List recently updated datasets and providers

## Examples

Example: List last updates

```sh
x dbnomics lastupdate
```

Example: Limit to 50 datasets

```sh
x dbnomics lastupdate --datasets-limit 50
```

## Usage

```sh
x dbnomics lastupdate [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--datasets-limit` | Number of datasets to return (max 100) |
| `--datasets-offset` | Number of datasets to skip |
| `--providers-limit` | Number of providers to return (max 100) |
| `--providers-offset` | Number of providers to skip |

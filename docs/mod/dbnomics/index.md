---
url: /mod/dbnomics/index.md
---
# x dbnomics index

Generate and query local dataset index

## Examples

Example: Download full dataset index from remote

```sh
x dbnomics index generate
```

Example: List all indexed datasets

```sh
x dbnomics index ls
```

Example: Search datasets containing GDP

```sh
x dbnomics index ls GDP
```

Example: Filter Eurostat datasets with grep

```sh
x dbnomics index ls | grep Eurostat | head -20
```

## Usage

```sh
x dbnomics index
```
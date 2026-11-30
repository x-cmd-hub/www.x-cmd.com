---
url: /mod/lsof.md
---
# x lsof

An enhanced module for lsof, providing a more intuitive interactive experience and more flexible data output.

It supports viewing open files in a TUI application, integrates with fzf for interactive search, and allows exporting results in TSV, CSV, or raw data formats for further processing.

## Examples

Displays open files in an interactive TUI app if outputting to a terminal, otherwise in TSV format

```sh
x lsof
```

Interactively search and view open files using fzf

```sh
x lsof fz
```

List open files in TSV (Tab-Separated Values) format

```sh
x lsof --tsv
```

View the list of open files in a TUI application

```sh
x lsof --app
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x lsof fz](/mod/lsof/fz.md) | Interactively search and view open files using fzf |

---
url: /mod/sysctl.md
---
# x sysctl

An enhanced module for sysctl, aiming to provide a more intuitive way to view kernel parameters.

It supports interactive mode, multiple output formats, and flexible filtering capabilities, greatly simplifying the viewing and analysis of kernel parameters.

## Examples

Displays kernel parameters in an interactive TUI app if outputting to a terminal, otherwise in TSV format

```sh
x sysctl
```

Interactively search and view kernel parameters using fzf

```sh
x sysctl fz
```

List kernel parameters in TSV (Tab-Separated Values) format

```sh
x sysctl --tsv
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x sysctl fz](/mod/sysctl/fz.md) | Interactively search and view kernel parameters using fzf |

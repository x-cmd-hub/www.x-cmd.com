---
url: /mod/env/gc.md
---
# x env gc

Uninstalls the specified package (if any) without affecting active packages or dependencies, then removes orphaned packages to free disk space.

## Examples

Interactive selection of specified pkg package for garbage collection

```sh
x env gc
```

Remove yq, jq and delete other recyclable packages. q

```sh
x env gc yq jq
```

## Usage

```sh
x env gc|cleanup [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | package name |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--force` | Force execution of the recycling mechanism |

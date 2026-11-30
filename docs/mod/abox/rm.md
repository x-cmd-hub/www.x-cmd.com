---
url: /mod/abox/rm.md
---
# x abox rm

Remove the specified abox container


::: tip Force removes container even if it's running.
If no container name is specified, removes the container named "abox-0" by default.
:::


## Examples

Remove the default container abox-0

```sh
x abox rm
```

Remove container named mybox

```sh
x abox rm mybox
```

## Usage

```sh
x abox rm [OPTIONS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Container name |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-n`, `--name` |  | Container name |

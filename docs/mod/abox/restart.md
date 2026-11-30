---
url: /mod/abox/restart.md
---
# x abox restart

Restart the specified abox container


::: tip
If no container name is specified, restarts the container named "abox-0" by default.
:::


## Examples

Restart the default container abox-0

```sh
x abox restart
```

Restart container named mybox

```sh
x abox restart mybox
```

## Usage

```sh
x abox restart <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Container name (optional, defaults to abox-0) |

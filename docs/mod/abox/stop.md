---
url: /mod/abox/stop.md
---
# x abox stop

Stop the specified abox container


::: tip
If no container name is specified, stops the container named "abox-0" by default.
:::


## Examples

Stop the default container abox-0

```sh
x abox stop
```

Stop container named mybox

```sh
x abox stop mybox
```

## Usage

```sh
x abox stop <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Container name (optional, defaults to abox-0) |

---
url: /mod/abox/pause.md
---
# x abox pause

Pause the specified abox container


::: tip Pausing container freezes its processes without stopping it.
If no container name is specified, pauses the container named "abox-0" by default.
:::


## Examples

Pause the default container

```sh
x abox pause
```

Pause container named mybox

```sh
x abox pause mybox
```

## Usage

```sh
x abox pause <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Container name (optional, defaults to abox-0) |

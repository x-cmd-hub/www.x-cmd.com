---
url: /mod/install/--info.md
---
# x install --info

Print the install recipe and project card together for a software


::: tip Equivalent to `x install --printinfo` then `x install --report`: the local install recipe on top,
the project card snapshot from x-cmd-install-stat below.
:::


## Examples

Show install methods and the project card for jq

```sh
x install --info jq
```

## Usage

```sh
x install --info <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Software name to query |

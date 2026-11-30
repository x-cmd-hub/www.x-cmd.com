---
url: /mod/abox/login.md
---
# x abox login

Login to container (start bash)


::: tip Starts a bash shell in the container for direct operation.
If no container name is specified, logs into container named "abox-0" by default.
:::


## Examples

Login to default container

```sh
x abox login
```

Login to container named mybox

```sh
x abox login mybox
```

## Usage

```sh
x abox login <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Container name (optional, defaults to abox-0) |

---
url: /mod/webtop/restart.md
---
# x webtop restart

Restart the Webtop container.

## Examples

Restart the container named x-webtop-40000

```sh
x webtop container restart x-webtop-40000
```

Restart the container with the suffix name 40000

```sh
x webtop container restart 40000
```

Restart the container with ID 1c574bbf68f1

```sh
x webtop container restart --id 1c574bbf68f1
```

## Usage

```sh
x webtop restart <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | container |

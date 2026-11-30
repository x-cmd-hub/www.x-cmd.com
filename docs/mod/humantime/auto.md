---
url: /mod/humantime/auto.md
---
# x humantime auto

Auto-detect input type and convert (default subcommand)

## Examples

Example: integer auto-converts to 1h

```sh
x humantime 3600
```

Example: string auto-converts to 9000s

```sh
x humantime 2h30m
```

## Usage

```sh
x humantime auto <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Time value (integer → readable, string → seconds) |

---
url: /mod/epoch/day.md
---
# x epoch day

Current integer day number (epoch/86400, stable within the same day)

## Examples

Example: current integer day number

```sh
x epoch day
```

Example: use day number as a path segment (good for day-bucketed archives)

```sh
mkdir -p "$HOME/data/$(x epoch day)"
```

## Usage

```sh
x epoch day|day_
```
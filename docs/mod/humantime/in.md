---
url: /mod/humantime/in.md
---
# x humantime in

Check if given seconds are within specified time range

## Examples

Example: is 240s within 5m? (yes, returns 0)

```sh
x humantime in 5m 240
```

Example: batch check multiple seconds within 1 hour

```sh
x humantime in 1h 3600 1800 900
```

## Usage

```sh
x humantime in <#1> <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Time range (e.g., 5m, 1h, 1d) |
| `#n` | Seconds to check (multiple allowed, all must pass) |

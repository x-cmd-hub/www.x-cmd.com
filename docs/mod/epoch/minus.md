---
url: /mod/epoch/minus.md
---
# x epoch minus

Calculate timestamp difference, with optional human-readable output


::: tip
How long did my task run? `start=$(x epoch ms)` at the start, `x epoch minus "$start"` at the end; add -H for 1h30m format
:::

::: tip
Compare two timestamps? `x epoch minus 1710000000 1700000000` gives the difference directly
:::


## Examples

Example: Seconds from that timestamp to now

```sh
x epoch minus 1710000000
```

Example: Difference between two timestamps (10,000 seconds)

```sh
x epoch minus 1710000000 1700000000
```

Example: Output time difference in 1h30m format

```sh
x epoch minus -H 1710000000
```

## Usage

```sh
x epoch minus
```
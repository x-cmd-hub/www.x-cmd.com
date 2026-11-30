---
url: /mod/humantime/tosec.md
---
# x humantime tosec

Convert readable format to seconds (default integer, use --decimal for float)


::: info
Does NOT accept `mo` (month) or `y` (year) — to avoid ambiguity and keep parsing unambiguous, `tosec_` only handles pure duration units.
:::


## Examples

Example: 2h30m to 9000 seconds (integer)

```sh
x humantime tosec 2h30m
```

Example: with decimal output 9000.000

```sh
x humantime tosec --decimal 2h30m
```

Example: 1 day to 86400 seconds

```sh
x humantime tosec 1d
```

## Usage

```sh
x humantime tosec <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Time string (e.g., 1d, 2h30m, 90s) |

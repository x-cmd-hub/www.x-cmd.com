---
url: /mod/humantime.md
---
# x humantime

Convert between seconds and human-readable time format.

Supports automatic input type detection (integers to readable format, strings to seconds).

Commonly used for cache expiration calculation, duration display, etc.



Time units: d(days), h(hours), m(minutes), s(seconds)


::: tip **Auto mode**: Input time directly, automatic type detection
- Integer (e.g., 3600) → readable format (1h)
- String (e.g., 2h30m) → seconds (9000)



**Explicit subcommands**: fromsec, tosec, toms, in, auto

**Internal functions**: fromsec_, tosec_ (return to x_ variable, no output)



**Unit convention**:
- d(day) h(hour) m(minute) s(second) — all lowercase; `m` is *always* minute (mandated by `x sleep 1m`)
- month is NOT supported by `tosec_` — month is calendar semantics (28/29/30/31 days + leap-year Feb 29); converting to fixed seconds is a lie
- year (`y`) is likewise NOT supported by `tosec_`
- For calendar decomposition, use `tovar__` (internal); month uses 2-char `mo`, **not** strftime's `m`/`M` — strftime is a *format* spec (`%m` = "month digit of an instant"), not a *unit* spec (`1m` = "1 month span"); borrowing its letters is a category error
:::


## Examples

Example: convert 3600 seconds to readable format (auto-detect)

```sh
x humantime 3600
```

Example: convert 2h30m to seconds (auto-detect)

```sh
x humantime 2h30m
```

Example: explicitly use fromsec subcommand to convert

```sh
x humantime fromsec 86400
```

Example: convert 1 day 12 hours to seconds

```sh
x humantime tosec 1d12h
```

Example: check if 240 seconds is within 5 minutes (exit 0 means yes)

```sh
x humantime in 5m 240
```

Example: use current timestamp when no arguments (EPOCHSECONDS)

```sh
x humantime
```

Example: supports fractional seconds (3661.5s = 1h1m1.5s)

```sh
x humantime 3661.5
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x humantime fromsec](/mod/humantime/fromsec.md) | Convert seconds to readable format (e.g., 3600 → 1h) |
| [x humantime tosec](/mod/humantime/tosec.md) | Convert readable format to seconds (default integer, use --decimal for float) |
| [x humantime toms](/mod/humantime/toms.md) | Convert readable format to milliseconds (e.g., 2h30m → 9000000) |
| [x humantime in](/mod/humantime/in.md) | Check if given seconds are within specified time range |
| [x humantime auto](/mod/humantime/auto.md) | Auto-detect input type and convert (default subcommand) |

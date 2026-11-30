---
url: /mod/epoch.md
---
# x epoch

Get, compute, and check Unix epoch timestamps; supports seconds / milliseconds / difference / range / file store


::: tip
Timing a script: `start=$(x epoch ms)` at the start, `x epoch minus "$start"` at the end, add -H for 1h30m format
:::

::: tip
Token or cache about to expire? `x epoch now --le 5m <ts>` for raw timestamps; `x epoch store is --le 5m <key>` for store files
:::

::: tip
Multiple scripts sharing a cache/lock file? Use store: defaults to $___X_CMD_ROOT_DATA/epoch/store/&lt;key&gt;, use --store to change the dir
:::

::: tip
`_`-suffixed subcmds (get_/ms_/real_/real3_/now_/minus_/read_) are silent variants: set x_ instead of printing, for further processing in scripts
:::


## Examples

Example: Current timestamp in seconds

```sh
x epoch get
```

Example: Current timestamp with millisecond decimal

```sh
x epoch real
```

Example: Seconds from that timestamp to now

```sh
x epoch minus 1710000000
```

Example: Stamp build artifacts with the current epoch

```sh
x epoch store write build-artifacts
```

Scenario: Validate token is between 10m and 1h old (about-to-expire check)

```sh
x epoch now --le 1h --ge 10m 1710000000
```

Scenario: Check timestamp in user cache dir is within the last 5 minutes

```sh
x epoch now --le 5m -f "$HOME/.local/cache/myapp.start.epoch"
```

Scenario: Stamp package metadata + 7-day TTL check (full flow)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

Scenario: User cache dir timestamp + 1-day TTL check

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x epoch get](/mod/epoch/get.md) | Get current Unix timestamp (integer seconds) |
| [x epoch ms](/mod/epoch/ms.md) | Get current Unix timestamp (integer milliseconds, e.g. 1710000000123) |
| [x epoch real](/mod/epoch/real.md) | Get current Unix timestamp (seconds with millisecond decimal, e.g. 1710000000.123) |
| [x epoch day](/mod/epoch/day.md) | Current integer day number (epoch/86400, stable within the same day) |
| [x epoch river](/mod/epoch/river.md) | A few coordinates on the river of time |
| [x epoch minus](/mod/epoch/minus.md) | Calculate timestamp difference, with optional human-readable output |
| [x epoch now](/mod/epoch/now.md) | Check whether a timestamp falls within a duration from now (--le and/or --ge required) |
| [x epoch store](/mod/epoch/store.md) | Store-backed epoch file operations (write, read, is, rm); supports --store/--fp path overrides |

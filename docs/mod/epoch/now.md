---
url: /mod/epoch/now.md
---
# x epoch now

Check whether a timestamp falls within a duration from now (--le and/or --ge required)


::: tip
Cron job running too often? In your script, `x epoch now --le 1m $(cat ts.txt)` exits 1 if not within 1 minute
:::

::: tip
Integer epoch uses second precision; fractional epoch (e.g. 1710000000.123) auto-uses millisecond precision, is detects this too
:::


## Examples

Example: Check whether the timestamp is within the last 5 minutes (typical token expiration check)

```sh
x epoch now --le 5m 1710000000
```

Example: Check whether the timestamp is between 10 minutes and 1 hour old

```sh
x epoch now --le 1h --ge 10m 1710000000
```

Example: Check 30-day TTL on user cache dir timestamp

```sh
x epoch now --le 30d -f "$HOME/.local/cache/myapp.start.epoch"
```

## Usage

```sh
x epoch now
```
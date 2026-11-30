---
url: /mod/date.md
---
# x date

Get current time, convert time formats, compute time differences


::: tip Default outputs current time in ISO format (equivalent to x date dump)
--&lt;fmt&gt; defaults to ISO when omitted; &lt;timestamp&gt; uses now when omitted

Supports seconds/milliseconds/decimal timestamps (1743038674 / 1743038674123 / 1743038674.123)
:::

::: tip
Developers could use timestamp_ for efficiency
:::


## Examples

Example: Output current time in ISO (default dump behavior)

```sh
x date dump
```

Example: String format suitable for filenames

```sh
x date dump --str
```

Example: UTC short ID

```sh
x date dump --vlid
```

Example: Convert timestamp to ISO (supports s/ms/decimal)

```sh
x date dump --iso 1743038674
```

Example: Custom strftime-style format output

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

Example: Get current timestamp (seconds)

```sh
x date timestamp
```

Example: Convert ISO time string to timestamp

```sh
x date timestamp '2026-03-27 12:00:00'
```

Example: Convert date string to timestamp

```sh
x date iso2ts '2026-03-27'
```

Example: Convert vlid short ID to timestamp

```sh
x date vlid2ts '260327_092434'
```

Example: Calculate days between two dates

```sh
x date diff '2026-01-01' '2026-03-27'
```

Example: Calculate distance from date to today

```sh
x date diff '2026-03-27'
```

Example: Compute difference between two epochs (seconds)

```sh
x date minus 1743038674 1743000000
```

Example: Show time difference in human-readable form

```sh
x date minus --human 1743038674 1743000000
```

Example: Compute difference in days

```sh
x date minus --day 1743038674 1743000000
```

Example: Subtract two date strings

```sh
x date minus --human '2025-03-27' '2025-03-26'
```

Example: Parse ISO time string to timestamp

```sh
x date parse '2026-03-27T09:24:34+0800'
```

Example: Parse time string with custom fmt

```sh
x date parse --fmt '%Y/%m/%d' '2026/03/27'
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x date dump](/mod/date/dump.md) | Format the current time or a timestamp; defaults to ISO when --&lt;fmt&gt; is omitted |
| [x date timestamp](/mod/date/timestamp.md) | Get current timestamp (seconds), or convert a time string to a timestamp (supports various ISO formats) |
| [x date timestamp_](/mod/date/timestamp_.md) | Get current timestamp into variable x_, or convert a time string to a timestamp (non-output form) |
| [x date iso2ts](/mod/date/iso2ts.md) | Convert an ISO format time string to a timestamp (seconds) |
| [x date vlid2ts](/mod/date/vlid2ts.md) | Convert a vlid format (YYMMDD_hhmmss) string to a timestamp (seconds) |
| [x date parse](/mod/date/parse.md) | Parse a formatted time string into an epoch timestamp (default fmt='%Y-%m-%dT%H:%M:%S%z', falls back to system TZ when no offset is given) |
| [x date diff](/mod/date/diff.md) | Calculate days between two dates (single arg calculates distance to today) |
| [x date minus](/mod/date/minus.md) | Compute the difference between two times (output seconds, human-readable duration, or days); accepts epoch seconds or date strings; single arg computes distance to now |
